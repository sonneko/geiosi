# 実行モデル

## 1. 構成要素

| 要素 | 形式 | 記述者 | 場所 |
| --- | --- | --- | --- |
| project | `.geiosi` | 人間 | `~/.geiosi/projects/<project>.geiosi` |
| plan | `.geiosi` | 上位の LLM／人間 | 任意 |
| prompt | Markdown | plan の記述者 | plan からの相対パス／spawn バンドル |
| モデルスキーマ | `.http` | レジストリ／人間 | `~/.geiosi/models/<id>.http`（[model-schema.md](model-schema.md)） |
| ツールスキーマ | TOML | レジストリ／人間 | `~/.geiosi/tools/<id>.toml`（[tool-schema.md](tool-schema.md)） |

## 2. ディレクトリ

```
~/.geiosi/
  projects/<project>.geiosi
  models/<id>.http                      ローカル定義（レジストリより優先）
  tools/<id>.toml
  registry.toml                         同期元の一覧
  registry.lock                         同期元ごとのコミットとファイルの sha256
  registry/<source>/{models,tools}/     同期されたスキーマ（読み取り専用）
  state/<project>/inbox.jsonl           人間宛ての報告
  state/<project>/runs/<run-id>/events.jsonl
  state/<project>/runs/<run-id>/bundles/<step>-<n>/
  daemon.sock
```

- スキーマの ID はファイル名から拡張子を除いたもの。
- `~/.geiosi` 配下はどの root にも含まれないため、plan からもツールからも参照・変更できない。

## 3. 用語

| 用語 | 定義 |
| --- | --- |
| run | plan の1回の実行 |
| root run | 手動またはトリガで開始した run。親は人間 |
| child run | spawn step が開始した run。親はその spawn step |
| run tree | root run と全ての子孫 run |
| step | run 内の実行単位。LLM step は独立した1回のモデル呼び出し |

## 4. step の実行

- 依存が全て解決した step を ready とし、宣言順に開始する。同時実行数は project の `parallel` まで。
- 同じイベント列からは常に同じ判断が導かれる（§8）。
- 権限判定：ファイルの読み書き・ツール実行・モデル呼び出しのたびに、静的検査とは別に caps で判定する。拒否されたら step は失敗する。
- 失敗：再試行を使い切ったエラー（通信、出力検証、`truncated`、権限、I/O、タイムアウト）、または予算超過。失敗すると run は `failed` になり、新しい step を開始せず、実行中の step は中止する。
- ツールの終了コードによる `fail` や子 run の `failed` は失敗ではなく variant として扱う。

## 5. LLM 呼び出しの組み立て

モデルスキーマの `${SYSTEM}` と `${INPUT}` に次を渡す。

**SYSTEM** = プロンプト本文 + step 種別ごとの生成指示

| 種別 | 生成指示 | 出力の拘束 |
| --- | --- | --- |
| text / write | `schema` 指定時のみ JSON Schema | `schema` |
| pick | 各 option の ID と説明 | `{choice: enum, note: string}` |
| call | ツールの description と引数 JSON Schema | ツールスキーマ由来の JSON Schema |
| spawn | 言語リファレンス、子 caps の内容（ツールの description と引数、モデルの対応機能と `@context`）、`budget`、`yield` | `{plan: string, files: {string: string}}` |

**INPUT** = `in` の各項目を記述順に次の形で並べたもの。フェンスは内容中の最長のバッククォート列より長くする。

````
### <名前> (<種類>)
```
<内容>
```
````

| 種類 | 名前 | 内容 |
| --- | --- | --- |
| file | スコープ | ファイル内容 |
| text / write | step 名 | 出力。grounding 時は末尾に出典一覧 |
| pick | step 名 | `choice: <id>` と `note: <自由文>` |
| call / exec | step 名 | 引数 JSON、`exit`、stdout、stderr（切り詰めた場合は印付き） |
| spawn | step 名 | status、result、reports |
| diagnostics | – | 直前の試行の検証エラー（再試行時のみ末尾に付加） |

出力の扱い：

- 出力は thinking を除いた本文。thinking はイベントログにのみ記録する。
- JSON 出力はスキーマで検証する。モデルが `feature json` を持たない場合は SYSTEM に JSON Schema を付加し、出力から JSON を抽出して検証する。
- 検証失敗・`truncated` は `retry` の範囲で再試行する。
- grounding の出典は `{url, title}` の列に正規化される。`write` のファイルには本文のみを書き、出典はイベントログに記録する。

## 6. 報告

報告は `report` 文により step の値を親へ送る。モードは報告する plan の caps の `report` 値で決まる。上限は project が定め、各階層の caps で狭められる。

| モード | 動作 |
| --- | --- |
| `none` | 報告できない（`report` 文は静的検査でエラー） |
| `queue` | 親の spawn step に蓄積する。子 run の終了時に spawn step の値に含め、replan 時には入力にも含める |
| `now` | 蓄積したうえで、子 run は新しい step を開始せず実行中の step を中止し、`halted` で終了する。親の spawn step は replan する（残りがなければ variant `halted`） |

root run の親は人間である。`queue` は `inbox.jsonl` に追記し、`now` は追記したうえで root run を `halted` で終了する。

## 7. spawn

1. spawn step のモデルがバンドルを出力する。
2. バンドルを `bundles/<step>-<n>/` に展開し、静的検査を行う。caps は spawn step の caps、予算は子 plan の `budget` ≤ spawn step の `budget`、子 plan の `result` の値の上限 ≤ `yield`。
3. 検査に失敗したら、診断を入力に付加して `retry` の範囲で再生成する。
4. 子 run を開始する。子 plan の `again` による連鎖が終わるまでを1つの子 run の流れとして待つ。
5. `now` の報告で子 run が `halted` になり、replan の残りがあれば、元の入力・直前のバンドル・蓄積した報告を入力として spawn step のモデルを再び呼び、1に戻る。
6. spawn step の値は status（`done` / `failed` / `halted`）、result（子 plan の `result` の値）、reports（蓄積された報告）。`yield` を超える分は報告の古い順に切り詰め、全文はイベントログに残す。

子 run tree の消費の合計が spawn step の `budget` を超えたら、子 run は予算超過で `failed` になる。

## 8. メインループ

- `geiosi daemon` がメインループを持つ。全てのイベントを単一のキューで処理する。
- runtime は純粋な遷移関数 `(状態, イベント) → (状態, エフェクト列)` である。adapter がエフェクト（モデル呼び出し、ツール実行、ファイル入出力、タイマ）を実行し、結果をイベントとしてキューに戻す。
- 全てのイベントを `events.jsonl` に追記する。イベント列を再生すると同じ状態と判断が再現される。

| イベント源 | 内容 |
| --- | --- |
| CLI | `geiosi run` などの要求 |
| `on every <d>` | 前回の開始から d 経過 |
| `on change <scopes>` | スコープ内のファイル変更（デバウンスあり） |
| 内部 | step の完了、報告、子 run の終了、`again` |

- entry の run が実行中に同じ entry のトリガが発火した場合、保留できるのは1件までで、それ以上はまとめる。実行中の entry 自身の run が起こした `on change` は無視する。
- run の終了状態は `done`・`failed`・`halted` のいずれか。
- `again`：run が `done` で終了し、条件が真なら、同じ plan を同じ親のもとで新しい run として開始する。連続回数が project の `chain` に達した場合、run は `failed`（chain）で終了する。run 間で値は引き継がず、引き継ぐものはファイルだけである。

## 9. 予算と見積り

単位はトークン。消費量はモデルスキーマで抽出した usage を使い、抽出できない場合は見積り値を使う。

### 9.1 静的見積り

```
E(plan)   = Σ_{LLM step s} (1 + retry_s) × C(s)
          + Σ_{spawn s} ((1 + retry_s) × (1 + replan_s) × C(s) + budget_s)
C(s)      = in_s + max_s + think_s
in_s      = tok(SYSTEM_s) + Σ_{入力 i} bound(i)
tok(x)    = ceil(bytes(x) / @bytes_per_token)
think_s   = モデルの @think.<level>（off は 0）
```

| 入力 | bound |
| --- | --- |
| file | 検査時点のファイルサイズによる tok |
| text / write / pick | 参照先の `max` |
| call / exec | 引数（call は参照先の `max`、exec は `arg` の tok）+ 2 × ツールスキーマの `output` による tok |
| spawn | 参照先の `yield` |

`again` の連鎖は静的見積りに含めず、実行時の上限（`chain`、`per day`、spawn の `budget`）で制限する。

### 9.2 実行時の強制

- 各 LLM 呼び出しの前に、実際の入力の tok + `max` + think を算出し、該当する全ての上限の残量（plan の `budget`、spawn の `budget`、project の `per run` / `per day`）を超えるなら呼び出さずに予算超過で失敗する。
- 呼び出し後、usage を全ての上限から差し引く。

## 10. イベントログ

| 記録するもの | 形 |
| --- | --- |
| run・step の開始と終了、状態、失敗理由 | 全文 |
| 権限判定（対象、caps、許可・拒否） | 全文 |
| モデル呼び出し | モデル ID、usage、出力本文、thinking、出典 |
| ファイル入力 | スコープと sha256 |
| ファイル出力 | スコープと sha256 |
| ツール実行 | 実行ファイルの絶対パス、argv、終了コード、stdout、stderr |
| spawn バンドル、検査結果、報告 | 全文 |

`${env.*}` で参照した値は、全ての記録で `***` に置き換える。

## 11. CLI

| コマンド | 動作 |
| --- | --- |
| `geiosi setup` | `~/.geiosi` を作成する |
| `geiosi daemon` | メインループを起動する |
| `geiosi check <file> [-p <project>] [--json]` | 静的検査。plan は `-p` 指定時に project に対する包含も検査する |
| `geiosi estimate <plan> -p <project> [--json]` | step ごとと合計の見積りを表示する |
| `geiosi fmt <file>...` | 正規形に整形する |
| `geiosi run <plan> -p <project>` | root run を開始し、終了まで進行を表示する。終了コードは結果に対応する |
| `geiosi status [<run>]` | run tree の状態 |
| `geiosi log <run>` | イベントログの表示 |
| `geiosi cancel <run>` | run tree を中止する |
| `geiosi inbox -p <project>` | 人間宛ての報告の表示と消化 |
| `geiosi sync` | レジストリの同期（差分表示、`registry.lock` の更新） |
| `geiosi tool gen <command>` | ツールスキーマの下書きを生成する |

`--json` の診断の形式：`{"severity": "error"|"warning", "code", "file", "line", "column", "message", "hint"}`。

## 12. 範囲外

OS レベルの隔離は行わない。ツールは daemon の実行ユーザの権限で動く。ツールに渡せる引数はツールスキーマが定める範囲に限られる。
