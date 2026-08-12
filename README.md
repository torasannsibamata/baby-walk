# AI-DLC 開発テンプレート（Android アプリ既定）

AI-DLC（AI-Driven Development Lifecycle）で開発を始めるためのテンプレート。
**このディレクトリをコピーして新規プロジェクトの起点にする。**

Android アプリ（Flutter）向けの既定値が入っているが、フロー本体は汎用であり、
`.aidlc/config.toml` の `project.type` と `rules.ui_mock.enabled` を変えれば他の種類の
プロダクトにも使える。

---

## 1. 新規プロジェクトの始め方

### 1.1 コピーする

```bash
cp -r ai-dlc-starter-kit-framework <新プロジェクト名>
cd <新プロジェクト名>
git init
```

`.aidlc/cycles/` は空の状態で入っている。ここに開発サイクルの成果物が溜まっていく。

### 1.2 前提ツールを確認する

| ツール | 用途 | 未導入時の挙動 |
|--------|------|--------------|
| `jq` | AI-DLC スクリプト群と PostToolUse hook | hook が警告を出して exit 0 するため **lint が無言でスキップされる** |
| `markdownlint-cli2` | Markdown の lint | hook が黙って何もしない |
| `gh` | Issue / PR 連携 | 関連機能をスキップして続行 |
| `dasel` | 設定ファイルの構造比較 | 一部のチェックがスキップされる |

`jq` と `markdownlint-cli2` は**両方入っていることを前提**にフローが組まれている。

### 1.3 埋める

| ファイル | 埋める内容 |
|---------|----------|
| `CLAUDE.md` | プロダクト名・1〜2 文の説明・開発環境の表 |
| `.aidlc/rules.md` | **プロダクト制約表（C-1…）**・コーディング規約・セキュリティ要件 |
| `.aidlc/config.toml` | `project.name` / `description` / レビューツール / 自動化モード |

**プロダクト制約表がこのテンプレートの中核**である。ここに書いた制約は
AI エージェントが独自判断で緩和・変更してはならないものとして扱われる。
技術的困難が見つかった場合、AI は制約を守ったままの代替案とトレードオフを提示し、
判断をユーザーに委ねる。

### 1.4 開発を始める

各フェーズは**新しいセッション**で開始する。

```text
インセプション進めて
```

本テンプレートはスキルを**プラグインではなくリポジトリ内に同梱**しているため、
`/aidlc` スラッシュコマンドは使えない。AI エージェントは以下を Read ツールで直接読み込む。

| フェーズ | エントリポイント |
|---------|----------------|
| オーケストレーター | `skills/aidlc/SKILL.md` |
| Inception（要件定義） | `skills/aidlc/steps/inception/index.md` |
| Construction（実装） | `skills/aidlc/steps/construction/index.md` |
| Operations（運用） | `skills/aidlc/steps/operations/index.md` |
| 共通ルール | `skills/aidlc/steps/common/rules-core.md` |

---

## 2. UI モックの扱い【本テンプレートの中核】

画面を持つプロダクトでは、**実装着手前にモックでユーザーの承認を得る**。
手順・形式・承認の取り方の Single Source of Truth は
[`skills/aidlc/steps/common/ui-mock.md`](./skills/aidlc/steps/common/ui-mock.md)。

### タイミング

モックは「各実装 Unit の設計工程の一部」ではなく、**それ自体が Unit 001** である。

```text
Unit 001  UI モック承認        ← コードを書かない
Unit 002  基盤・永続化・i18n   ← 001 に依存
Unit 003+ 機能 Unit            ← 001 / 002 に依存
```

画面 Unit だけでなく**永続化 Unit も Unit 001 に依存させる**。
入力項目はスキーマを決めるため、モック未承認でスキーマを確定させると、
承認時の指摘がデータ移行を伴う手戻りになる。

### 形式

- **単一 HTML ファイルで自己完結**させる（外部 CDN・Web フォント・リモート画像を参照しない）
- 全画面を 1 枚に縦に並べ、`01.` `02.` の連番を付ける
- ダミーは実データ相当の長さ・件数にする。**空状態・上限付近・極端に長い入力値**も描く
- 正本はリポジトリ内の HTML。閲覧用に複製した場合も、指摘の反映は正本に対して行う

テンプレート: [`skills/aidlc/templates/ui_mockup_template.html`](./skills/aidlc/templates/ui_mockup_template.html)

### 見た目の正しさは数値で検証する

図形配置を含む画面は、提示前に**要素間の最小距離・固定要素による遮蔽・
描画領域からのはみ出し**を数値で確認する。「目視で問題なさそう」は検証として認めない。

> 実プロジェクトで、この 3 種の欠陥がいずれも **2 往復の人間による目視レビューを通過した**。
> 数値を計算した時点で即座に検出できたものばかりだった。人間はモックを「雰囲気」で見る。

### 承認の記録

承認は**ユーザーの明示的な発話**で取り、**原文のまま**引用して記録する。
`automation_mode=semi_auto` でもモック承認は自動承認の対象外。
留保付き承認（「モックとしては OK。細かい操作感はテストで見たい」等）の留保内容は、
実機テストへの申し送りとして残す。

### 無効化

CLI ツール・ライブラリ・バッチ処理など画面を持たないプロダクトでは、
`rules.ui_mock.enabled = "auto"`（既定）が自動的にスキップする。
明示的に切る場合は `"false"` を設定する。

---

## 3. Android アプリ開発の指針

技術的な判断基準は
[`skills/aidlc/guides/android-flutter.md`](./skills/aidlc/guides/android-flutter.md) に集約している。
特に効くもの:

- **依存パッケージは評判ではなく事実で選ぶ**。pub.dev で最終公開日を確認し、
  `flutter pub deps --no-dev` で実行時依存グラフに何が入るかまで見る
- **多言語基盤は Unit 002（基盤 Unit）に置く**。後から多言語化すると全画面の手戻りになる
- **`lib/domain/` が Flutter / DB に依存しないことをテストで強制する**
- **派生値をテーブルの列に持たない**（算出式の変更がデータ移行になる）
- **リリース制約は基盤 Unit の時点で前倒し検証する**。`flutter build apk --release` を 1 回通し、
  merged manifest の権限と `applicationId` を確認する。`applicationId` は公開後に変更できない
- **自作の検査は検査そのものをテストする**。一度も失敗を見ていない検査は機能する保証がない

---

## 4. リポジトリ構成

```text
.aidlc/
  config.toml          プロジェクト設定
  rules.md             プロダクト制約・コーディング規約・セキュリティ要件（サイクル横断）
  operations.md        運用引き継ぎ情報（サイクル横断）
  cycles/              サイクルごとの成果物（開発とともに増える）
skills/
  aidlc/               フロー本体（steps / templates / guides / scripts）
  aidlc-setup/         セットアップ
  reviewing-*/         フェーズ別 AI レビュー
  ...
bin/                   CI 用の構造チェックスクリプト
docs/
  configuration.md     設定キーのリファレンス
  translations/        AI-DLC 方法論の日本語訳
CLAUDE.md              プロジェクト固有の前提と AI 振る舞い規約
AGENTS.md              CLAUDE.md を読まない AI 向けのエントリポイント
```

`skills/` と `bin/` は**開発プロセス用の資材**であり、プロダクトの成果物ではない。
アプリ本体（`lib/` / `android/` 等）とは責務を混ぜない。

---

## 5. サイクルの進め方

Inception → Construction → Operations を 1 サイクルとし、`vX.Y.Z` 単位で回す。

- サイクル成果物は `.aidlc/cycles/{CYCLE}/` に溜まる
- `.aidlc/rules.md` と `.aidlc/operations.md` は**全サイクル共通で引き継がれる**
- Operations 完了後、新しい `CYCLE` で Inception を開始する
- 各 Unit の完了時に検証コマンド（`flutter analyze` / `flutter test` 等）を実行し、結果を履歴に記録する

---

## 6. 参照ドキュメント

- [設定キーのリファレンス](docs/configuration.md)
- [UI モックの手順（SoT）](skills/aidlc/steps/common/ui-mock.md)
- [Android アプリ開発ガイド](skills/aidlc/guides/android-flutter.md)
- [AI-DLC 方法論の日本語訳](docs/translations/README.md)
- [トラブルシューティング](skills/aidlc/guides/troubleshooting.md)

## ライセンス

[LICENSE](LICENSE) を参照。AI-DLC 方法論は AWS が提唱するもので、
`docs/translations/` の翻訳文書は [NOTICE](docs/translations/NOTICE) に従う。
