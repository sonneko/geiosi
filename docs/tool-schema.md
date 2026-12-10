# ツールスキーマ（TOML）

## 1. 原則

- LLM はツールに渡したい内容を JSON で出力する。geiosi はそれをスキーマで検証し、argv を組み立てて実行する。シェルは介さない。
- argv に現れるのは、スキーマが定義したフラグと、検証を通った値だけである。
- 権限の単位はツール ID（ファイル名から拡張子を除いたもの）。より細かい権限は、より狭いスキーマを別の ID で定義して表す。

## 2. `[tool]`

| キー | 必須 | 既定 | 意味 |
| --- | --- | --- | --- |
| `command` | ✓ | – | 実行ファイル（§6） |
| `description` | ✓ | – | LLM に示す説明 |
| `transport` | – | `"argv"` | `"argv"` または `"lmtct"`（[lmtct.md](lmtct.md)） |
| `fixed` | – | `[]` | 常に command の直後に置く引数。LLM には示さない |
| `end_of_options` | – | `true` | 位置引数の前に `--` を置く |
| `ok_exit` | – | `[0]` | variant `ok` とみなす終了コード |
| `timeout` | – | `"60s"` | 超えたらプロセスを終了させ、step は失敗する |
| `output` | – | `65536` | stdout・stderr それぞれの取り込み上限（バイト） |
| `env` | – | `[]` | daemon から引き継ぐ環境変数名。これ以外の環境変数は渡さない |
| `stdin` | – | なし | 標準入力に渡す引数名。なければ標準入力は閉じる |
| `version` | – | なし | バージョン要件（semver 範囲） |
| `version_args` | – | `["--version"]` | バージョン取得に使う引数。出力中の最初の semver を使う |
| `extends` | – | なし | 基底のツール ID（§7） |
| `drop` | – | `[]` | `extends` 時に除く引数名 |

## 3. `[args.<name>]`

`<name>` は `[a-z][a-z0-9_]*`。JSON のキーになる。

| キー | 必須 | 既定 | 意味 |
| --- | --- | --- | --- |
| `type` | ✓ | – | `string` `int` `bool` `enum` `path` |
| `description` | ✓ | – | LLM に示す説明 |
| `required` | – | `false` | 必須 |
| `flag` | – | なし | フラグ。なければ位置引数 |
| `flag_style` | – | `"separate"` | `separate`（`-e v`）、`joined`（`--e=v`）、`attached`（`-ev`） |
| `position` | 位置引数で ✓ | – | 位置引数の順序 |
| `repeat` | – | `false` | 値を配列で受け取る。フラグは要素ごとに繰り返し、位置引数は要素を順に並べる |
| `order` | – | `0` | フラグの並び順 |
| `values` | enum で ✓ | – | 許される値 |
| `pattern` | – | なし | string が全体一致すべき正規表現 |
| `min` / `max` | – | なし | int の範囲 |
| `prefix` | – | なし | path の接頭辞（セグメント単位で一致） |
| `exists` | – | `false` | path が存在すること |
| `exclusive_group` | – | なし | 同じグループの引数は同時に指定できない |

- `bool` は `flag` 必須。true のときフラグのみを置く。
- 位置引数として `repeat` にできるのは、`position` が最大のもの1つだけ。

## 4. LLM への提示

`call` step の SYSTEM には `description` と、引数から導いた JSON Schema を含める。

- `{"type": "object", "additionalProperties": false}`。各引数をプロパティとし、`required`・`enum`・`pattern`・`minimum`/`maximum` を反映する。`repeat` は配列にする。
- `exclusive_group` は各引数の説明に記載し、検証は geiosi が行う。

## 5. 検証

| 対象 | 規則 |
| --- | --- |
| 全体 | 未定義のキーは不可。`required` の引数が揃っている |
| `exclusive_group` | 指定は1つまで。グループ内に `required` があれば、ちょうど1つ |
| `string` | NUL を含まない。`end_of_options = false` のとき、`-` で始まる位置引数は不可 |
| `int` | 整数で `min`/`max` の範囲内 |
| `enum` | `values` に含まれる |
| `path` | 相対パスであること。正規化後に `..` で root の外に出ないこと。実パス解決後も作業 root の内側にあること。`prefix` と `exists` を満たすこと |

## 6. 実行

### 6.1 command の解決

- 絶対パスならそのまま使う。
- それ以外は daemon 起動時の `PATH` から探す。どの project の root の内側にもある `PATH` 要素は探索から除く。
- 解決できない場合、または `version` を満たさない場合は、静的検査でエラーになる。

### 6.2 argv の組み立て（`transport = "argv"`）

1. 解決した command の絶対パス
2. `fixed`
3. 指定されたフラグ引数を（`order`, 名前）の順に並べる。bool は true のときフラグのみ、それ以外は `flag_style` に従う
4. 位置引数があり、`end_of_options` が true なら `--`
5. 位置引数を `position` の順に並べる

`stdin` に指定した引数は argv に置かず、標準入力に書き込む。

### 6.3 プロセス

| 項目 | 値 |
| --- | --- |
| 作業ディレクトリ | step の `in <root>` の実パス |
| 環境変数 | `env` に列挙したもののみ |
| 出力 | stdout・stderr をそれぞれ `output` バイトまで取り込む。超えた分は捨て、切り詰めの印を付ける |
| 結果 | `{args, exit, stdout, stderr}`。`exit ∈ ok_exit` なら `ok`、それ以外は `fail` |

例：引数 `{"pattern": "--pre=sh", "paths": ["src"]}` を §8 の `rg-search` に渡すと、argv は次のようになる。

```
/usr/bin/rg --no-config --color=never --line-number -e --pre=sh -- src
```

## 7. 派生（`extends`）

派生スキーマは基底を狭めることしかできない。

| 項目 | 規則 |
| --- | --- |
| `command`, `transport` | 変更不可 |
| `fixed` | 基底の後ろに追加する |
| `drop` | 引数を除く |
| `[args.x]` | 基底の同名引数に制約を加える：`required = true`、`values` の部分集合、より長い `prefix`、より狭い `min`/`max`、`pattern` の追加（基底と両方に一致すること）、`exists = true` |
| その他の `[tool]` のキー | 上書きできる |

基底より広げる指定はエラーになる。

## 8. 例

```toml
# tools/rg-search.toml
[tool]
command = "rg"
description = "正規表現でファイル内容を検索する"
fixed = ["--no-config", "--color=never", "--line-number"]
ok_exit = [0, 1]
version = ">=14"

[args.pattern]
type = "string"
flag = "-e"
required = true
description = "検索する正規表現"

[args.ignore_case]
type = "bool"
flag = "-i"
description = "大文字小文字を区別しない"

[args.paths]
type = "path"
position = 1
repeat = true
exists = true
description = "検索対象（root からの相対パス）"
```

```toml
# tools/rg-src.toml
[tool]
extends = "rg-search"
description = "src/ 以下を検索する"
drop = ["ignore_case"]

[args.paths]
required = true
prefix = "src/"
```

```toml
# tools/cargo-test.toml
[tool]
command = "cargo"
description = "Rust のテストを実行する"
fixed = ["test", "--color=never"]
end_of_options = false
timeout = "15m"
env = ["PATH", "HOME", "CARGO_HOME", "RUSTUP_HOME"]

[args.package]
type = "string"
flag = "-p"
pattern = "[a-z0-9_-]+"
description = "対象パッケージ"

[args.workspace]
type = "bool"
flag = "--workspace"
description = "ワークスペース全体を対象にする"
```

## 9. 下書きの生成

`geiosi tool gen <command>` は `<command> --help`（`transport = "lmtct"` では `describe` メッセージ）から下書きを生成する。下書きでは `[tool]` 以外の全ての引数がコメントアウトされている。
