# geiosi 言語

## 1. ファイル種別

| 種別 | トップレベル宣言 | 記述者 | 置き場所 |
| --- | --- | --- | --- |
| project ファイル | `project` を1つ | 人間 | `~/.geiosi/projects/<project>.geiosi`（`<project>` は宣言名と一致） |
| plan ファイル | `plan` を1つ | 上位の LLM（root plan は人間も可） | 任意。spawn で生成された plan はバンドル内 |

- 絶対パスは project ファイルにのみ現れる。plan は root 名経由のスコープでのみファイルを指す。
- plan はモデル・ツールを定義せず、ID（スキーマのファイル名）で参照する。
- プロンプトは Markdown ファイルとして分離し、plan からは相対パスで参照する。

## 2. 字句

| 要素 | 定義 |
| --- | --- |
| 文字コード | UTF-8。改行は LF または CRLF |
| コメント | `//` から行末まで |
| 文の終端 | 改行。`,` で終わる行は次の行に継続する |
| 識別子 `ident` | `[a-z][a-z0-9_-]*`。予約語は使用不可 |
| 文字列 `string` | `"..."`。エスケープは `\"` `\\` `\n` `\t` のみ |
| 整数 `int` | `[0-9]+` |
| トークン数 `tokens` | `int` に任意で接尾辞 `k`（×1,000）または `M`（×1,000,000） |
| 期間 `duration` | `int` に接尾辞 `s` `m` `h` `d` |
| スコープ `scope` | `<root>:/<path>`。§5.1 |
| 値 `value` | `string`、`int`、`true`、`false`、`[` 値の並び `]` |

予約語：
`project plan root read write tool in model ground spawn report budget per run day chain parallel entry on every change caps text to append pick option call exec arg max think retry when is not after schema prompt yield replan result again true false none queue now web off low mid high`

## 3. 文法（EBNF）

```ebnf
file         = project | plan ;

project      = "project" ident "{" NL { project-item } "}" ;
project-item = root-def | cap | budget-limit | chain | parallel | entry ;
root-def     = "root" ident "=" string NL ;
budget-limit = "budget" tokens "per" ( "run" | "day" ) NL ;
chain        = "chain" int NL ;
parallel     = "parallel" int NL ;
entry        = "entry" ( file-scope | string ) trigger { trigger } NL ;
trigger      = "on" ( "every" duration | "change" scope-list ) ;

plan         = "plan" ident "{" NL { plan-item } "}" ;
plan-item    = caps | "budget" tokens NL | step | report | again | result ;

caps         = "caps" "{" NL { cap } "}" NL ;
cap          = "read" scope-list NL
             | "write" scope-list NL
             | "tool" ident-list "in" ident-list NL
             | "model" ident-list NL
             | "ground" ground-kind NL
             | "spawn" int NL
             | "report" report-mode NL ;
ground-kind  = "web" ;
report-mode  = "none" | "queue" | "now" ;

step         = text | write | pick | call | exec | spawn ;
text         = "text"  ident "{" NL { llm-field | schema-field } "}" NL ;
write        = "write" ident "to" file-scope [ "append" ] "{" NL { llm-field | schema-field } "}" NL ;
pick         = "pick"  ident "{" NL { llm-field | option } "}" NL ;
call         = "call"  ident ident "in" ident "{" NL { llm-field } "}" NL ;
exec         = "exec"  ident ident "in" ident "{" NL { flow-field | arg } "}" NL ;
spawn        = "spawn" ident "{" NL { llm-field | caps | spawn-field } "}" NL ;

llm-field    = "model" ident NL
             | "prompt" string NL
             | "in" input { "," input } NL
             | "max" tokens NL
             | "think" ( "off" | "low" | "mid" | "high" ) NL
             | "ground" ground-kind NL
             | "retry" int NL
             | flow-field ;
flow-field   = "when" cond NL
             | "after" ident-list NL ;
schema-field = "schema" string NL ;
option       = "option" ident string NL ;
arg          = "arg" ident "=" value NL ;
spawn-field  = "budget" tokens NL | "yield" tokens NL | "replan" int NL ;

input        = ident [ "?" ] | file-scope ;
cond         = ident "is" [ "not" ] ident { "|" ident } ;
report       = "report" ident [ "when" cond ] NL ;
again        = "again" "when" cond NL ;
result       = "result" ident NL ;

scope-list   = scope { "," scope } ;
ident-list   = ident { "," ident } ;
```

`file-scope` はワイルドカードを含まない `scope`。

## 4. project

| 文 | 必須 | 既定 | 意味 |
| --- | --- | --- | --- |
| `root <name> = "<abs>"` | 1つ以上 | – | root 名と実ディレクトリの対応 |
| cap（§5） | – | 無権限 | project 全体の権限の上限 |
| `budget <n> per run` | ✓ | – | 1つの root run（子孫を含む）の消費上限 |
| `budget <n> per day` | – | 無制限 | 直近24時間の消費上限 |
| `chain <n>` | – | 0 | `again` による連続実行の上限回数 |
| `parallel <n>` | – | 4 | 同時に実行する step 数の上限 |
| `entry <plan> on ...` | – | – | トリガで起動する plan の登録（[runtime.md](runtime.md) §8） |

- root の実パスは存在するディレクトリであること。root 同士が包含関係にあってはならない。`~/.geiosi` を含む／`~/.geiosi` に含まれる root は不可。
- `on change` のスコープは project の `read` に含まれること。

## 5. caps

caps は権限の集合。project 本体・plan の `caps`・spawn step の `caps` で同じ文を使う。

| 文 | 権限 |
| --- | --- |
| `read <scopes>` | geiosi 自身によるファイル読み込み（`in` のファイル入力） |
| `write <scopes>` | geiosi 自身によるファイル書き込み（`write` step の出力先） |
| `tool <ids> in <roots>` | ツール ID を、指定 root を作業ディレクトリとして実行する |
| `model <ids>` | モデル ID の呼び出し |
| `ground web` | Web grounding の利用 |
| `spawn <n>` | spawn のネスト深さの上限。省略時 0 |
| `report <mode>` | 上位への報告モード。省略時 `none`（[runtime.md](runtime.md) §6） |

ツールに渡せる引数の範囲はツールスキーマが定める。caps はツール ID と root の組より細かい単位を持たない。

### 5.1 スコープ

| 形 | 一致する対象 |
| --- | --- |
| `r:/**` | root `r` 全体 |
| `r:/p/**` | `p` 自身とその全子孫 |
| `r:/p/*` | `p` の直下の要素 |
| `r:/p` | `p` のみ |

- パス区切りは `/`。セグメントに `.`・`..`・空・`*` を含むものは不可。空白などを含むパスは `r:"/p q/a.md"` と書く。
- 照合は実パス解決（シンボリックリンク展開）後に行う。解決後に root の外を指すものはどのスコープにも一致しない。

### 5.2 包含関係

スコープ `a ⊆ b` は次で定義する（`under(x, p)` は x が p 自身または p の子孫）。

| a \ b | `q/**` | `q/*` | `q` |
| --- | --- | --- | --- |
| `p/**` | `under(p, q)` | 偽 | 偽 |
| `p/*` | `under(p, q)` | `p = q` | 偽 |
| `p` | `under(p, q)` | `parent(p) = q` | `p = q` |

caps `A ⊆ B` は次の全てを満たすこと。

| 次元 | 条件 |
| --- | --- |
| read / write | A の各スコープが B のいずれかのスコープに包含される |
| tool | A の各（ID, root）の組が B に含まれる |
| model / ground | 集合として包含 |
| spawn | A の値 ≤ B の値 |
| report | A の値 ≤ B の値（`none < queue < now`） |

caps の階層：`project ⊇ root plan の caps ⊇ spawn step の caps ⊇ 子 plan の caps ⊇ …`。spawn step の `spawn` 値は、その step を含む plan の `spawn` 値より小さいこと。包含しない caps は切り詰めずにエラーとする。

## 6. plan

| 要素 | 必須 | 意味 |
| --- | --- | --- |
| `caps { }` | ✓ | この plan が使う権限の上限 |
| `budget <n>` | ✓ | この plan の1回の run（子孫を含む）の消費上限 |
| step | 1つ以上 | §7 |
| `report <step> [when <cond>]` | – | step の値を上位へ報告する |
| `again when <cond>` | 0〜1 | run 終了時に条件が真なら同じ plan を新しい run として再実行する |
| `result <step>` | 0〜1 | run の値（親の spawn step に返る） |

plan には反復構文がない。反復は `again`・報告による replan・project の `entry` トリガとしてメインループが行う。

## 7. step

1つの LLM step は1回の独立したモデル呼び出しであり、会話履歴を持たない。モデルが見るのはプロンプト・`in` で指定した入力・step 種別ごとに geiosi が生成する指示だけである。出力（thinking を除く）がそのまま step の結果になる。

### 7.1 種別

| 種別 | モデルの出力 | step の値 | variant | 必要な caps |
| --- | --- | --- | --- | --- |
| `text <n>` | テキスト（`schema` 指定時は JSON） | 出力 | – | model |
| `write <n> to <file> [append]` | テキスト（`schema` 指定時は JSON） | 出力。ファイルは出力全体で置換（`append` は末尾に追記） | – | model, write |
| `pick <n>` | `{"choice": <option>, "note": <自由文>}` | choice と note | 各 `option` | model |
| `call <n> <tool> in <root>` | ツール引数の JSON | args, exit, stdout, stderr | `ok`, `fail` | model, tool |
| `exec <n> <tool> in <root>` | なし（引数は `arg` で固定） | args, exit, stdout, stderr | `ok`, `fail` | tool |
| `spawn <n>` | バンドル `{"plan": <plan>, "files": {<名前>: <内容>}}` | status, result, reports | `done`, `failed`, `halted` | model, spawn |

- `call` / `exec`：geiosi が引数 JSON をツールスキーマで検証し、コマンドを組み立てて実行する（[tool-schema.md](tool-schema.md)）。終了コードがスキーマの `ok_exit` に含まれれば `ok`。
- `write`：書き込みは一時ファイルからの置換で行い、途中の内容が残らない。
- `spawn`：[runtime.md](runtime.md) §7。

### 7.2 フィールド

| フィールド | 対象 | 必須 | 既定 | 意味 |
| --- | --- | --- | --- | --- |
| `model <id>` | LLM step | ✓ | – | モデル ID |
| `prompt "<path>"` | LLM step | ✓ | – | プロンプト（`.md`）。plan ファイル（またはバンドル）からの相対パス |
| `in <input>, ...` | LLM step | – | – | 入力。記述順にモデルへ渡す |
| `max <tokens>` | LLM step | ✓ | – | 出力トークン上限 |
| `think <level>` | LLM step | – | `off` | 推論量 |
| `ground web` | LLM step | – | – | Web grounding を使う |
| `retry <n>` | LLM step | – | 0 | 失敗時の再試行回数 |
| `schema "<path>"` | text, write | – | – | 出力を JSON Schema で拘束する（`.json`） |
| `option <id> "<説明>"` | pick | 2つ以上 | – | 選択肢と、モデルに示す説明 |
| `arg <name> = <value>` | exec | – | – | ツール引数 |
| `caps { }` | spawn | ✓ | – | 子 plan の権限の上限 |
| `budget <tokens>` | spawn | ✓ | – | 子 run 全体（`again` の連鎖と replan 後の run を含む）の消費上限 |
| `yield <tokens>` | spawn | ✓ | – | step の値（子の result と報告）の大きさの上限 |
| `replan <n>` | spawn | – | 0 | `now` 報告による再計画の上限回数 |
| `when <cond>` | 全 step | – | – | 実行条件。複数あれば全て真のとき実行 |
| `after <steps>` | 全 step | – | – | 順序だけの依存 |

パスは相対・`..` 禁止。

### 7.3 入力

| 形 | 内容 |
| --- | --- |
| `<step>` | step の値。その step が skip されたらこの step も skip |
| `<step>?` | step の値。その step が skip されたら入力から除く |
| `<file-scope>` | ファイル内容。`read` に包含されること |

### 7.4 依存・条件・skip

- 依存は `in`・`when` の参照・`after` から決まる。依存グラフは非循環であること。
- `when <s> is a|b`：s の variant が a または b のとき真。`is not` は否定。
- 次のいずれかで step は skip される：`when` が偽、`when` の参照先が skip、`?` なしの `in` の参照先が skip。
- `after` は参照先の完了または skip を待つ（合流に使う）。
- `report` / `again` の条件が skip された step を参照する場合は偽。`report` / `result` が skip された step を参照する場合は何もしない。

## 8. 静的検査

`geiosi check` と spawn バンドルの受理時に行う。違反は全てエラー（`think` のみ警告）。

1. 構文、名前の一意性、参照先の存在、予約語
2. 依存グラフの非循環
3. フィールドの必須・適用可否・既定値
4. `when` / `again` / `report` の参照先が variant を持ち、指定 variant が存在する
5. caps の包含（§5.2）。root plan は project、子 plan は spawn step の caps に対して
6. step の使用資源が plan の caps に包含される：`model`、（tool, root）、`in` のファイル ⊆ read、`write` の出力先 ⊆ write、`ground`、spawn の caps ⊆ plan の caps、spawn 深さ。`report` 文があれば caps の `report` が `none` でない
7. 同じファイルへの複数の `write` は依存で順序付けられている。`in` のファイルが同じ plan の他の `write` step の出力先なら、その step に依存している
8. `prompt` / `schema` のファイルが存在する。バンドルではバンドル内のファイルのみ参照できる
9. `exec` の `arg` がツールスキーマの検証を通る
10. モデルの対応機能：`ground web` はモデルスキーマに `feature ground.web` が必要。`schema` は常に可（非対応モデルでは模擬）。`think` は非対応モデルでは無視して警告
11. 見積り（[runtime.md](runtime.md) §9）：各 LLM step の入力と出力の和がモデルの `@context` 以下、plan の見積り ≤ plan の `budget` ≤ 上位の上限（project の `per run`、または spawn step の `budget`）
12. `again` は project の `chain` が1以上のときのみ可

`geiosi fmt` は正規形（2スペースインデント、1行1文、フィールドは §7.2 の順）を出力する。

## 9. 例

### 9.1 project

```geiosi
project myapp {
  root ws    = "/home/me/src/myapp"
  root notes = "/home/me/notes/myapp"

  read   ws:/**, notes:/**
  write  ws:/src/**, ws:/notes/**, notes:/**
  tool   cargo-test, rg-search in ws
  model  claude-opus, gemini-flash
  ground web
  spawn  2
  report now

  budget 3M per run
  budget 30M per day
  chain  5

  entry ws:/.geiosi/fix-tests.geiosi on change ws:/src/**
  entry "/home/me/plans/digest.geiosi" on every 1d
}
```

### 9.2 plan

```geiosi
plan fix-tests {
  caps {
    read   ws:/**
    write  ws:/src/**, ws:/notes/**
    tool   cargo-test, rg-search in ws
    model  claude-opus, gemini-flash
    spawn  1
    report now
  }
  budget 2M

  exec test cargo-test in ws {
    arg workspace = true
  }

  pick triage {
    when   test is fail
    model  gemini-flash
    prompt "prompts/triage.md"
    in     test, ws:/notes/known-issues.md
    max    1k
    option local   "原因が1ファイル内で完結する"
    option spread  "複数箇所の調査が必要"
  }

  write fix to ws:/src/lib.rs {
    when   triage is local
    model  claude-opus
    prompt "prompts/fix.md"
    in     triage, test, ws:/src/lib.rs
    max    16k
    think  high
    retry  1
  }

  spawn investigate {
    when   triage is spread
    model  claude-opus
    prompt "prompts/investigate.md"
    in     triage, test
    max    8k
    think  high
    caps {
      read   ws:/**
      write  ws:/src/**
      tool   cargo-test, rg-search in ws
      model  gemini-flash
      report now
    }
    budget 1M
    yield  4k
    replan 2
  }

  write log to ws:/notes/fix-log.md append {
    after  fix
    model  gemini-flash
    prompt "prompts/log.md"
    in     triage, investigate?
    max    1k
  }

  report investigate when investigate is halted
  again when test is fail
}
```

### 9.3 spawn バンドル（`investigate` の出力）

```json
{
  "plan": "plan parser-bug {\n  caps {\n    read   ws:/**\n    write  ws:/src/parser/**\n    tool   rg-search in ws\n    model  gemini-flash\n    report now\n  }\n  budget 600k\n\n  call find rg-search in ws {\n    model  gemini-flash\n    prompt \"find.md\"\n    max    500\n  }\n\n  pick cause {\n    model  gemini-flash\n    prompt \"cause.md\"\n    in     find, ws:/src/parser/mod.rs\n    max    1k\n    option located \"原因箇所を特定した\"\n    option outside \"原因が parser の外にある\"\n  }\n\n  write patch to ws:/src/parser/mod.rs {\n    when   cause is located\n    model  gemini-flash\n    prompt \"patch.md\"\n    in     cause, ws:/src/parser/mod.rs\n    max    12k\n  }\n\n  report cause when cause is outside\n  result cause\n}\n",
  "files": {
    "find.md": "...",
    "cause.md": "...",
    "patch.md": "..."
  }
}
```
