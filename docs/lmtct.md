# LMTCT（Language Model Tool Calling Tunnel）

標準入出力の上で、geiosi と常駐する外部プログラム（peer）の間のツール呼び出しを中継する。ツールスキーマで `transport = "lmtct"` を指定したツールに使う。

## 1. トランスポート

| 項目 | 規定 |
| --- | --- |
| 起動 | `command` + `fixed` で起動する。作業ディレクトリと環境変数はツールスキーマに従う（[tool-schema.md](tool-schema.md) §6.3） |
| 単位 | （project, ツール ID, root）ごとに1プロセス。最初の呼び出しで起動する |
| stdin | geiosi → peer |
| stdout | peer → geiosi |
| stderr | 自由形式。イベントログに取り込む |
| 符号化 | UTF-8、1行に1つの JSON オブジェクト（NDJSON）。1行は最大 16 MiB |

## 2. メッセージ

| type | 方向 | フィールド | 意味 |
| --- | --- | --- | --- |
| `hello` | g → p | `version: 1`, `tool: string` | 起動直後に1回送る |
| `ready` | p → g | `version: 1` | `hello` への応答。これ以前に `call` は送らない |
| `call` | g → p | `id: string`, `args: object` | 呼び出し。`args` はツールスキーマで検証済み |
| `result` | p → g | `id: string`, `exit: int`, `stdout: string`, `stderr: string` | `call` への応答 |
| `cancel` | g → p | `id: string` | 呼び出しの中止要求 |
| `describe` | g → p | – | 引数定義の要求（`geiosi tool gen` 用） |
| `schema` | p → g | `args: object` | `describe` への応答。値はツールスキーマの `[args]` と同じ構造 |
| `shutdown` | g → p | – | 終了要求。peer は 5 秒以内に終了する |

全てのメッセージは `type` フィールドを持つ。

## 3. 規則

- `id` はプロセス内で一意。複数の `call` を同時に送ることがあり、`result` は順不同で返してよい。
- `call` 1つにつき `result` は1つ。`cancel` 後の `result` は送っても送らなくてもよく、届いても geiosi は捨てる。
- ツールスキーマの `timeout` と `output` は `result` にも適用する。時間切れの呼び出しは失敗となり、`cancel` を送る。
- 不正な JSON、未知の `type`、未知の `id` への `result`、`ready` 前の応答は規約違反とする。規約違反があればプロセスを終了させ、実行中の呼び出しは全て失敗する。
- `result` は argv ツールと同じ `{args, exit, stdout, stderr}` として扱い、`ok_exit` で variant を決める。

## 4. 例

```
g→p {"type":"hello","version":1,"tool":"issue-create"}
p→g {"type":"ready","version":1}
g→p {"type":"call","id":"c1","args":{"title":"parser panics on empty input","labels":["bug"]}}
p→g {"type":"result","id":"c1","exit":0,"stdout":"#128","stderr":""}
g→p {"type":"shutdown"}
```
