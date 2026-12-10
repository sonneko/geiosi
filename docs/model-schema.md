# モデルスキーマ（`.http`）

1つのモデルスキーマは、1回の LLM 呼び出しのリクエストと、そのレスポンスを正規化された結果に還元する規則を定める。ストリーミングや WebSocket はこの還元の過程でのみ扱い、step から見える結果は常に1つにまとまっている。

## 1. 構造

```
@<メタデータ> = <値>          0行以上
<リクエスト行>
<ヘッダ>                      0行以上
                              空行
<本文 | WebSocket メッセージ列>
                              空行
> <ディレクティブ>             0行以上
```

`//` で始まる行はコメント。

## 2. メタデータ

| キー | 必須 | 意味 |
| --- | --- | --- |
| `@context` | ✓ | 入力と出力の合計トークン上限 |
| `@max_output` | ✓ | 出力トークン上限（step の `max` はこれ以下） |
| `@bytes_per_token` | ✓ | 見積りに使う1トークンあたりのバイト数 |
| `@think.low` / `@think.mid` / `@think.high` | – | 各推論量で消費する thinking トークンの上限 |
| `@timeout` | – | 1回の呼び出し全体の制限時間（既定 `10m`） |
| `@idle_timeout` | – | ストリームでイベントが途絶えてよい時間（既定 `60s`） |
| `@retry_status` | – | 再試行の対象にする HTTP ステータス（既定 `429, 500, 502, 503, 504`） |

## 3. リクエスト

| 形 | リクエスト行 | 本文 |
| --- | --- | --- |
| HTTP | `<METHOD> <URL>` | JSON 1つ |
| WebSocket | `WEBSOCKET <URL>` | 送信するメッセージの列。区切り行は `===`。`=== wait-for-server` の区切りでは、サーバからメッセージを1つ受信してから次を送る |

## 4. 変数

| 変数 | 型 | 内容 |
| --- | --- | --- |
| `${SYSTEM}` | 文字列 | [runtime.md](runtime.md) §5 の SYSTEM |
| `${INPUT}` | 文字列 | [runtime.md](runtime.md) §5 の INPUT |
| `${MAX_TOKENS}` | 整数 | step の `max` |
| `${SCHEMA}` | JSON | 出力を拘束する JSON Schema（`feature json` 内でのみ使用可） |
| `${env.<NAME>}` | 文字列（秘密） | daemon の環境変数。記録時は伏せる |

置換は出現位置の文脈に合わせてエスケープする。

| 文脈 | 処理 |
| --- | --- |
| JSON の文字列リテラル内 | JSON 文字列としてエスケープ |
| JSON の値の位置 | 整数・JSON 型の変数のみ可。そのまま埋め込む |
| URL | パーセントエンコード |
| ヘッダ値 | そのまま。CR・LF を含む値はエラー |

文字列型の変数を JSON の値の位置に置くとエラー。置換後の本文と各メッセージは妥当な JSON であること。

## 5. 機能（feature）

```
> feature <name> [@<n>] = <JSON Merge Patch>
```

機能を使う step では、置換後の本文（WebSocket では n 番目のメッセージ、既定は 1）に RFC 7396 の Merge Patch を適用する。配列はパッチの値で置き換わる。

| name | 使われる条件 | 定義がない場合 |
| --- | --- | --- |
| `json` | 出力を JSON Schema で拘束する step | プロンプトによる模擬と出力検証 |
| `think.low` / `think.mid` / `think.high` | `think` 指定 | `think` を無視する（警告） |
| `ground.web` | `ground web` 指定 | 静的検査でエラー |

## 6. レスポンスの還元

### 6.1 方式

```
> stream none | sse | ndjson | ws
```

| 方式 | イベントの単位 | 終了 |
| --- | --- | --- |
| `none`（既定） | レスポンス本文全体を1イベントとする | 本文の終端 |
| `sse` | Server-Sent Events の1イベント（`data:` 行を連結） | `done` 条件、または接続終了 |
| `ndjson` | 1行 | `done` 条件、または接続終了 |
| `ws` | 受信メッセージ1つ | `done` 条件（必須）。それ以前に切断されたらエラー |

各イベントで参照できるもの：`$`（JSON として解析した値。解析できなければ未定義）、`raw`（生の文字列）、`event`（SSE のイベント名）。

### 6.2 抽出規則

```
> <field> = <path>             最後に得られた値で上書き
> <field> += <path>            得られた値を順に連結（citations は追加）
> citations += <path> {url: <path>, title: <path>}
> truncated when <cond>
> done when <cond>
```

| field | 必須 | 意味 |
| --- | --- | --- |
| `text` | ✓ | 本文（step の出力） |
| `thinking` | – | 推論の内容（ログのみ） |
| `citations` | – | 出典。対応付けの中の path は、要素を `$` とする相対パス |
| `usage.input` / `usage.output` | – | 実際の消費トークン |
| `error` | – | 値が得られたら呼び出しはエラー |

- `truncated` が真になった呼び出しは失敗とし、step の `retry` の対象にする。
- 全てのイベントを処理した結果を `{text, thinking, citations, usage, truncated}` として step に渡す。途中の部分的な結果は step に渡さない。
- HTTP ステータスが 2xx 以外の場合はエラー。メッセージは `error` の抽出値、なければ本文の先頭を使う。`@retry_status` に含まれるステータスと接続エラーは、指数バックオフで `retry` の範囲で再試行する。
- 中断された呼び出しは、再試行時に最初からやり直す。

### 6.3 パス式

```ebnf
path    = ( "$" | "raw" | "event" ) { segment } ;
segment = "." name | "." string | "[" int "]" | "[*]" | "[" name ( "=" | "!=" ) literal "]" ;
literal = string | number | "true" | "false" | "null" | bare ;
cond    = path ( "==" | "!=" ) literal ;
```

- 評価結果は値の列。該当がなければ空。
- `[k=v]` は、配列に対しては条件に合う要素を選び、オブジェクトに対しては条件に合えばそのまま通す。キー k がない場合、`=` は偽、`!=` は真。
- `bare` は `[A-Za-z0-9_.-]+`。文字列として扱う。
- `cond` は、評価結果のいずれかが条件を満たせば真。

## 7. 例

### 7.1 HTTP + SSE

```http
@context = 200000
@max_output = 64000
@bytes_per_token = 3.5
@think.low = 2048
@think.mid = 8192
@think.high = 32000

POST https://api.anthropic.com/v1/messages
x-api-key: ${env.ANTHROPIC_API_KEY}
anthropic-version: 2023-06-01
content-type: application/json

{
  "model": "claude-opus-4-5",
  "max_tokens": ${MAX_TOKENS},
  "stream": true,
  "system": "${SYSTEM}",
  "messages": [{"role": "user", "content": "${INPUT}"}]
}

> feature json = {"output_format": {"type": "json_schema", "schema": ${SCHEMA}}}
> feature think.low = {"thinking": {"type": "enabled", "budget_tokens": 2048}}
> feature think.mid = {"thinking": {"type": "enabled", "budget_tokens": 8192}}
> feature think.high = {"thinking": {"type": "enabled", "budget_tokens": 32000}}
> feature ground.web = {"tools": [{"type": "web_search_20250305", "name": "web_search"}]}

> stream sse
> text += $[type=content_block_delta].delta[type=text_delta].text
> thinking += $[type=content_block_delta].delta[type=thinking_delta].thinking
> citations += $[type=content_block_delta].delta[type=citations_delta].citation {url: $.url, title: $.title}
> usage.input = $[type=message_start].message.usage.input_tokens
> usage.output = $[type=message_delta].usage.output_tokens
> truncated when $[type=message_delta].delta.stop_reason == "max_tokens"
> error = $[type=error].error.message
> done when $.type == "message_stop"
```

### 7.2 WebSocket

```http
@context = 128000
@max_output = 4096
@bytes_per_token = 4

WEBSOCKET wss://api.openai.com/v1/realtime?model=gpt-realtime
Authorization: Bearer ${env.OPENAI_API_KEY}

{"type": "session.update", "session": {"type": "realtime", "instructions": "${SYSTEM}", "output_modalities": ["text"], "max_output_tokens": ${MAX_TOKENS}}}
=== wait-for-server
{"type": "conversation.item.create", "item": {"type": "message", "role": "user", "content": [{"type": "input_text", "text": "${INPUT}"}]}}
===
{"type": "response.create"}

> stream ws
> text += $[type=response.output_text.delta].delta
> usage.input = $[type=response.done].response.usage.input_tokens
> usage.output = $[type=response.done].response.usage.output_tokens
> truncated when $[type=response.done].response.status_details.reason == "max_output_tokens"
> error = $[type=error].error.message
> done when $.type == "response.done"
```

### 7.3 ローカル LLM（NDJSON）

```http
@context = 32768
@max_output = 8192
@bytes_per_token = 4

POST http://localhost:11434/api/chat
Content-Type: application/json

{
  "model": "qwen3:32b",
  "stream": true,
  "messages": [
    {"role": "system", "content": "${SYSTEM}"},
    {"role": "user", "content": "${INPUT}"}
  ],
  "options": {"num_predict": ${MAX_TOKENS}}
}

> feature json = {"format": ${SCHEMA}}
> feature think.high = {"think": true}

> stream ndjson
> text += $.message.content
> thinking += $.message.thinking
> usage.input = $.prompt_eval_count
> usage.output = $.eval_count
> truncated when $.done_reason == "length"
> error = $.error
> done when $.done == true
```
