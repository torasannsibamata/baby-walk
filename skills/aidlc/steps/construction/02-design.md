# Construction Phase 設計（`construction.02-design`）

> Phase 1/Phase 2 境界・`depth_level` 分岐・AI レビュー分岐・`automation_mode` ゲート判定は `steps/construction/index.md` §2 に集約されている。本ファイルは Phase 1（設計）の詳細手順のみを含む。

**重要**: このフェーズでは設計ドキュメントのみ作成する。実装コードは Phase 2 で設計承認後に書く。設計レビューで承認を得るまで、コードファイルを作成・編集してはいけない（`depth_level=minimal` での省略を除く）。

## 対象 Unit が UI モック承認 Unit の場合

対象 Unit が UI モック承認 Unit（Inception ステップ 4 で切り出した `001-ui-mockup-approval` 等）の場合、本ファイルのステップ 1（ドメインモデル設計）は**実施しない**。エンティティを確定させるのは後続の永続化 Unit の責務であり、ここで先に決めると承認前のスキーマ確定になる。

Phase 1 の成果物は論理設計のみとし、以下を含める。

| 項目 | 内容 |
|------|------|
| 画面インベントリ | 画面の一覧と連番（`01.` `02.` …）、各画面の目的 1 文 |
| 画面遷移 | 画面間の遷移経路と遷移手段（タブ / スワイプ / 戻る等） |
| 情報構造 | 各画面に何を出し、何を出さないか |
| UI 決定事項 `D-n` | 見た目から読み取れない判断（閾値・算出式・寸法定数・文言選定理由） |

`D-n` の書き方と記録対象は `steps/common/ui-mock.md` §7 を参照する。ステップ 2（論理設計）・ステップ 3（設計レビュー）は通常どおり実施し、承認後に Phase 2（モック HTML の作成と承認取得）へ進む。

## ステップ0: 事前コード読込み

> 適用条件: depth_level != minimal の場合のみ必須。minimal は設計ステップ自体スキップ可のため N/A。

設計起草前に改修対象機能の既存実装コードを Read し、ドメインモデル / 論理設計の冒頭に以下 3 観点を記述する。これは「既存実装の挙動を読まずに設計起草」を主因とする Round 1 設計レビュー反復を構造的に予防するための工程（v2.6.5 / #679 / Unit 002 で導入）。

### (a) Read 対象ファイル + 目的

改修予定の既存実装ファイル（パスと Read 目的の 1 文）を表形式で列挙する。consumer プロジェクト由来のファイルも含めて、設計判断の根拠となる範囲をすべて挙げる。

### (b) 設計時に意識すべき挙動

既存実装のエッジケース・副作用・依存関係・後方互換上の制約など、設計起草時に踏まえるべき挙動を箇条書きで記述する。

### (c) 既存実装に基づく代替案検討

`refactor` / `extend` / `replace` 等の主要な実装方針候補について、既存実装との適合性（採用 / 却下 + 根拠）を比較記述する。

**失敗時アクション**: 設計レビュー (`reviewing-construction-design`) の「### 設計プロセス」観点で「事前コード読込みセクション存在 / 内容充足」が不足判定された場合、修正されるまで Round 反復する。

## ステップ1: ドメインモデル設計

**タスクステータスを更新してください（着手時: `in_progress`、完了時: `completed`）。**

`depth_level` 別の動作差分は `steps/construction/index.md` §2.3 を参照（`minimal` スキップ可、`comprehensive` でドメインイベント追加）。スキップ時は「設計省略（depth_level=minimal）」を履歴記録。

- **対話形式**: 不明点は `[Question]` / `[Answer]` タグで記録し、**一問一答形式**でユーザーと対話しながら構造と責務を定義
- **成果物**: `.aidlc/cycles/{{CYCLE}}/design-artifacts/domain-models/[unit_name]_domain_model.md`（テンプレート: `templates/domain_model_template.md`）
- **重要**: **コードは書かず**、エンティティ・値オブジェクト・集約・ドメインサービスの構造と責務のみを定義

## ステップ2: 論理設計

**タスクステータスを更新してください（着手時: `in_progress`、完了時: `completed`）。**

`depth_level` 別の動作差分は `steps/construction/index.md` §2.3 を参照（`minimal` スキップ可、`comprehensive` でシーケンス図・状態遷移図追加）。

- **対話形式**: 同様に**一問一答形式**で対話しながらコンポーネント構成とインターフェースを定義
- **成果物**: `.aidlc/cycles/{{CYCLE}}/design-artifacts/logical-designs/[unit_name]_logical_design.md`（テンプレート: `templates/logical_design_template.md`）
- **重要**: **コードは書かず**、アーキテクチャパターン、コンポーネント構成、API設計の概要のみを定義

## ステップ3: 設計レビュー

**タスクステータスを更新してください（着手時: `in_progress`、完了時: `completed`）。**

> **順序制約**: `steps/common/review-flow.md` の手順を確認してからレビューを実行すること。設計承認なしに Phase 2（実装）に進むことは禁止。

1. **AI レビュー実施**（`steps/common/review-flow.md` に従う。`review_mode` / `automation_mode` 分岐は `steps/construction/index.md` §2.4/§2.8 参照）
2. レビュー結果を反映
3. **セミオートゲート判定**: `steps/construction/index.md` の「§2.4 automation_mode 分岐」に従う（詳細: `common/rules-automation.md`）。

**承認なしで実装フェーズに進んではいけない**（`automation_mode=semi_auto` での自動承認を除く）

