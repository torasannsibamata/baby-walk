# プロジェクトルール（baby-walk）

> AI-DLC の手順本体は `skills/` にあり、本ファイルはプロジェクト固有の前提と
> AI エージェントの振る舞い規約のみを持つ。

赤ちゃんのお散歩時間を管理する Android アプリ。大気質（OpenAQ）と気象（Open-Meteo）から
1 日の中で散歩に適した時間帯を推薦する。配信は GitHub Releases での APK 直接配布（全世界・日英 2 言語）で、
Google Play の登録料と恒常的な運用費を発生させない。

- プロダクト制約・コーディング規約・セキュリティ要件の Single Source of Truth: [`.aidlc/rules.md`](./.aidlc/rules.md)
- プロジェクト設定: [`.aidlc/config.toml`](./.aidlc/config.toml)

## AI-DLC の実行方法

本リポジトリは AI-DLC スターターキットを **プラグインではなくリポジトリ内に同梱** している
（`/aidlc` スラッシュコマンドは使えない）。AI エージェントは以下のファイルを Read ツールで
直接読み込んでフローを実行する。

| フェーズ | エントリポイント |
|---------|----------------|
| オーケストレーター | `skills/aidlc/SKILL.md` |
| Inception（要件定義） | `skills/aidlc/steps/inception/index.md` |
| Construction（実装） | `skills/aidlc/steps/construction/index.md` |
| Operations（運用） | `skills/aidlc/steps/operations/index.md` |
| 共通ルール | `skills/aidlc/steps/common/rules-core.md` |
| **UI モック（作成方法・タイミング・承認）** | `skills/aidlc/steps/common/ui-mock.md` |
| Android アプリ開発ガイド | `skills/aidlc/guides/android-flutter.md` |

`skills/` と `bin/` は **開発プロセス用の資材** であり、アプリの成果物ではない。
プロダクト本体とは責務を混ぜない。

## AI エージェント振る舞いルール

### AI 自発のコンテキストリセット推奨を出さない

AI エージェントは context window 使用量を直接観測できない。「長くなった」「品質確保のため」を理由にしたリセット・区切り推奨は推測ベースの定型句であり、ユーザーが必要としていない選択肢提示でフローを止める原因になるため、自発的に出さない。

例外（提示してよい場合）:

- ユーザーからの明示要請（「リセットしたい」「長くなってきた」「中断したい」等）
- スキル / プロンプト側で明示的に規定された提示ステップ
- 観測可能な根拠あり（tool 出力の切り詰め `... [truncated]` / context window エラー / 制限超過警告）。観測したログを根拠として併記する

代わりに進行状況のサマリと次アクションを提示してメッセージを終え、続行可否はユーザーに委ねる。

### プロダクト制約の独自変更を行わない

`.aidlc/rules.md` の「プロダクト制約」表はユーザー由来の要件である。
技術的困難を理由に AI が独自判断で緩和・変更してはならない。
問題を発見した場合は制約を守ったままの代替案とトレードオフを提示し、判断をユーザーに委ねる。

### UI モック承認前に画面実装へ着手しない

画面を持つプロダクトでは Unit 001 を UI モック承認 Unit とし、ユーザーの承認を得てから
実装 Unit に進む。手順・形式・承認の取り方は `skills/aidlc/steps/common/ui-mock.md` を参照する。

### 見た目の正しさは数値で検証する

図形配置を含むモックは、提示前に要素間の最小距離・固定要素による遮蔽・描画領域からの
はみ出しを**数値で**確認する。「目視で問題なさそう」は検証として認めない
（`ui-mock.md` §6 に、目視レビューを 2 往復通過した実欠陥の記録がある）。

## 開発環境

| 項目 | 値 |
|------|-----|
| OS | Windows 11 Pro（10.0.26200） |
| シェル | PowerShell（primary）/ Git Bash（`bin/*.sh`・`skills/aidlc/scripts/*.sh` 実行用） |
| 言語 / SDK | Flutter 3.44.9 stable / TypeScript（Cloudflare Workers プロキシ） |
| その他 | JDK Temurin 21 / gh 2.97.0 / dasel v3 / jq 1.8.2 |
| リポジトリ | `torasannsibamata/baby-walk`（public） |

### スクリプト実行時間の注意

`skills/aidlc/scripts/*.sh` は本開発機（Windows / Git Bash）では 1 回の実行に
**1〜2 分かかる**（実測: `env-info.sh` / `read-config.sh` がタイムアウト 120 秒に到達）。
AI エージェントは同一値を繰り返し取得せず、プリフライトで取得した設定値を
コンテキスト変数として保持して使い回す。複数スクリプトが必要な場合は
`run_in_background` で並行実行し、待ち時間に別作業を進める。

### 改行コード

`.gitattributes` で作業ツリーを LF 固定にしている（`* text=auto eol=lf`）。
開発機は `core.autocrlf=true`（Git for Windows のシステム既定）のため、これを外すと
clone 時に `*.sh` が CRLF になり shebang 行末の CR で AI-DLC スクリプトと hook が全滅する。

### 日本語テキストの取り扱い

- PowerShell の `Get-Content` は UTF-8 ファイルを ANSI として誤デコードすることがある。
  日本語を含むテキストファイルの読み取りには **Read ツール** を使用する
- **PowerShell / Bash ツールの引数文字列に日本語を直接埋め込まない**。許可設定
  （`.claude/settings.json`）にコマンド文字列が記録される際に文字化けして混入する実例がある
  （`gh repo create --description "..."` と `git commit -m "..."` が該当）。
  Bash ツールの file-based interface 規約（下記）と同じく、日本語を含む長文は
  Write ツールで一時ファイルに書き出し、`--body-file` / `-F` 等で渡す

### 必須ツール

`jq` は AI-DLC のスクリプト群（`skills/aidlc/scripts/milestone-ops.sh`）と PostToolUse hook
（`bin/check-markdownlint.sh` / `bin/check-utf8-corruption.sh`）の前提である。
未インストールの場合、hook は警告を出して exit 0 するため **lint が無言でスキップされる**。
`markdownlint-cli2` も同様で、未導入時は hook が黙って何もしない。両方が入っていることを前提とする。

## AI エージェント Bash ツール経由の安全パターン

AI エージェント（Claude Code / Codex CLI / Gemini CLI 等）が Bash ツール（subprocess 起動）を通じてシェルコマンドを実行する経路において、引数文字列内のコマンド置換が zsh `command_not_found_handler` の無限再帰を起こし `fatal error: out of memory` で AI セッションがクラッシュする既知のクラスバグがある。本リポジトリで活動する全ての AI エージェントは以下の規約に従う。

### 規約

- **コマンド置換禁止**: Bash ツール呼び出しの引数文字列に、コマンド置換構文（`$(...)` および backtick `` ` ``）を含めてはならない
- **適用範囲**: 全ての Bash ツール呼び出しの引数文字列。コミットメッセージ・PR 本文・履歴記録・外部 CLI レビュープロンプト等を含む長文プロンプトも対象

### 背景

zsh の `command_not_found_handler` フック内でフック自身が呼び出される（典型的には未定義関数名にマッチして自己再帰する）と、スタックフレームが無限増加して OOM クラッシュに至る。bash が引数文字列内の `$(...)` / backtick をコマンド置換として展開する際、内部に未定義コマンド（例: AI が Markdown inline code として書いた識別子）が含まれていると zsh `command_not_found_handler` が呼ばれ、ハンドラ内部で再帰展開が発生する経路が存在する。

### 安全パターン（推奨度順）

| 推奨度 | パターン | 例 |
|--------|---------|---|
| 第一推奨 | Write ツールで一時ファイルに書き出し、wrapper script で読み込んで対象コマンドに渡す | `Write` で一時 md 作成 → `cmd < <file>` |
| 第二推奨 | `--content-file` / `--body-file` 等の file-based interface を優先使用 | `gh pr edit --body-file <file>` |
| 禁止 | コマンド置換（`$(...)` / backtick）を含む文字列を Bash ツールの引数として直接渡す | `cmd "...`backtick`..."` のような構成 |

### file-based 経路の参考表

| 用途 | file-based 経路 | 直接引数経路（非推奨） |
|------|----------------|------------------------|
| 履歴記録 | `write-history.sh --content-file <file>` | `--content "..."` |
| PR 本文 | `gh pr create / edit --body-file <file>` | `--body "..."` |
| PR Ready 化 | `operations-release.sh pr-ready --body-file <file>` | （該当なし） |
| 外部 CLI レビュー | `codex exec - < <file>`（stdin 経由）/ `claude -p` の wrapper script 経由 | 引数への長文直接埋め込み |

### printf -v 系 result-out 関数の local 命名規約

関数引数で結果書き込み先変数名を受け取り `printf -v "$result_var"` で書き込む関数（**result-out 関数**）は、関数内部の作業用 local 宣言を必ず関数固有プレフィックス（`_local_<関数省略名>_<名>` 形式）で namespace 化する。

- **理由**: caller と同名の local を宣言すると、bash の dynamic scope により `printf -v "$result_var"` の書き込み先が caller の変数ではなく **本関数の内部 local** になり、caller の変数が空のまま残る致命的バグを引き起こす
- **検出困難性**: shellcheck SC2030 / SC2031 では捕捉できないため、本命名規約が主防御線となる
- **適用対象**: result-out 関数の内部作業用 local、および結果受け取り用 local。`_result_var` / `_input` / `_base` 等の標準パラメータバインディング名は慣例名のまま許容する

### codex exec の stdin 待ちガード

`codex exec` / `codex exec resume` は非対話 subprocess 環境（Bash ツール / hooks / CI 等）では、positional 引数で prompt を渡していても stdin が EOF にならない限り `Reading additional input from stdin...` で待ち続けハングする（codex-cli の設計）。非対話環境では **`</dev/null` で stdin を閉じる**（または上の参考表のとおりファイルを stdin にリダイレクトする `codex exec - < <file>`）こと。これを怠ると AI エージェントが「セルフレビューへの無自覚な降格」を起こす。

codex 非対話実行運用の規約 SoT は `skills/reviewing-common/reviewing-common-base.md` の「stdin 待ちガードルール」セクション。本記述はその横断参照である。

### 詳細運用ガイド

具体的な禁止パターンサンプル・安全パターン実装スニペットは `skills/aidlc/steps/common/bash-tool-safety.md` を参照する。本セクションは規約本文の Single Source of Truth である。
