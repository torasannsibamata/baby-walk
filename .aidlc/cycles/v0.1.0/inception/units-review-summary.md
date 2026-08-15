# レビューサマリ: Unit 定義

## 基本情報

- **サイクル**: v0.1.0
- **フェーズ**: Inception
- **対象**: Unit 定義承認前レビュー（`story-artifacts/units/001`〜`008`）

---

## Set 1: 2026-08-15

- **レビュー種別**: Unit 定義承認前（focus: inception / skill: `reviewing-inception-units`）
- **使用ツール**: claude（外部 CLI / パス 1）
- **反復回数**: 3
- **結論**: 指摘0件（Round 3 で clean）

### 指摘一覧

| # | 重要度 | 内容 | 対応 | バックログ |
|---|--------|------|------|-----------|
| 1 | 高 | `.aidlc/cycles/v0.1.0/story-artifacts/units/004-recommendation-domain.md`, `.aidlc/cycles/v0.1.0/story-artifacts/units/006-place-and-age-settings.md` - Intent の未確定 [Question] 7 件のうち「最寄り観測局の距離上限の具体値」の確定責務がどの Unit にも属していない。Unit 004 は「7 件のうち 6 件を確定させる」と書き距離上限を含めていない一方、Unit 006 は「距離上限は Unit 004 で確定する」と書いており矛盾していた | 修正済み（`005-data-layer.md` 責務・見積もりに距離上限の確定責務を追加。`004-recommendation-domain.md` 概要・境界に「残る 1 件は Unit 005 が確定させる」を明記。`006-place-and-age-settings.md` の参照先を Unit 005 に修正） | - |
| 2 | 中 | `.aidlc/cycles/v0.1.0/story-artifacts/units/005-data-layer.md`, `.aidlc/cycles/v0.1.0/story-artifacts/units/006-place-and-age-settings.md` - 「最寄り観測局の解決」と「距離上限の適用」が両 Unit の責務に重複記述され、距離上限外フラグの生成主体がどちらにも読める | 修正済み（`005-data-layer.md`: 解決と判定の実装主体であることと、欠損 4 種類の生成主体であり他 Unit で中継・再判定しないことを明記。`006-place-and-age-settings.md`: 結果の表示・保存のみで再判定しないことを責務と境界に明記し、依存に Unit 005 を追加） | - |
| 3 | 中 | `.aidlc/cycles/v0.1.0/story-artifacts/units/005-data-layer.md` - 永続化層でありながら Unit 001 に依存せず、`skills/aidlc/steps/common/ui-mock.md` §1 の適用が Unit 003（例外理由を明記）と非対称 | 修正済み（`005-data-layer.md` 依存関係節: キャッシュのスキーマは API レスポンスとドメイン層の要求で決まりユーザー入力項目に由来しないため §1 の趣旨に該当しない旨を、Unit 003 と同形式で明記。ユーザー入力を永続化する Unit 006 は Unit 001 に依存させていることも併記） | - |
| 4 | 中 | `.aidlc/cycles/v0.1.0/story-artifacts/user_stories.md`, `.aidlc/cycles/v0.1.0/story-artifacts/units/003-api-proxy.md`, `.aidlc/cycles/v0.1.0/story-artifacts/units/006-place-and-age-settings.md`, `.aidlc/cycles/v0.1.0/story-artifacts/units/007-recommendation-screen.md`, `.aidlc/cycles/v0.1.0/story-artifacts/units/008-distribution.md` - トレーサビリティ表が割り当てているのに Unit 側の「含まれるユーザーストーリー」に記載が無い箇所が 3 件（003 のストーリー 8 / 008 のストーリー 10 / 006・007 のストーリー 11） | 修正済み（各 Unit に側面注記付きで追記。`user_stories.md` の対応表のストーリー 6 行も「005（観測局解決・距離上限判定）/ 006（選択 UI・永続化）」に更新） | - |
| 5 | 低 | `.aidlc/cycles/v0.1.0/story-artifacts/user_stories.md` - Unit 001 が対応表に現れないのに Unit 001 側は「ストーリー 1 / 2 / 4 / 6 / 7 の画面表現部分」を列挙しており非対称 | 修正済み（`user_stories.md` 対応表に脚注を追加: Unit 001 はコードを書かないため表に計上しないが、画面表現の確定に関与する旨） | - |
| 6 | 低 | `.aidlc/cycles/v0.1.0/story-artifacts/units/004-recommendation-domain.md` - [Question] 6 件の確定という調査比重の大きい設計作業と推薦アルゴリズム本体の実装が 1 Unit に集約され、最大の単一 Unit になっている | 修正済み（`004-recommendation-domain.md` 見積もりに実装順序メモを追加: Unit 002 完了後すぐ着手でき Unit 003 と並行着手が有利。しきい値はアルゴリズムの入力であり分離すると設計が二重になるため凝集性を優先して単一 Unit のままとする判断を明記） | - |
| 7 | 低 | `.aidlc/cycles/v0.1.0/story-artifacts/units/005-data-layer.md` - 概要が改訂で追加された中核責務（観測局解決・距離上限判定・距離上限の確定）を反映しておらず、概要と責務節が食い違う。指摘 #1 の解決先そのものが概要から読み取れず、帰属の見失いが再発しうる | 修正済み（`005-data-layer.md` 概要: 観測局解決・距離上限判定・距離上限の具体値の確定・欠損 4 種の生成主体であることを 3 文で追記） | - |
| 8 | 低 | `.aidlc/cycles/v0.1.0/story-artifacts/units/003-api-proxy.md`, `.aidlc/cycles/v0.1.0/story-artifacts/units/005-data-layer.md` - 「観測局解決」の語がプロキシの転送（003）とアプリ側の最寄り解決（005）の両方に現れ、層の違いが語面から読み取れない。また Unit 005 の取得列挙から観測局一覧エンドポイントが落ちていた | 修正済み（`003-api-proxy.md`: 責務を「エンドポイントの転送（観測局一覧 / latest / 時間別実測）」とし「どの観測局が最寄りかを判断するロジックは持たない」を明記、境界にも追加。`005-data-layer.md`: 取得列挙に「観測局一覧（最寄り解決の材料）」を追加） | - |

### Round 4 新領域判定

Round 3 で完了したため該当なし（Round 4 に到達していない）。

### 検証済みの構造的性質（Round 3 時点）

- **依存グラフに循環なし**: 001:なし / 002→001 / 003:なし / 004→002 / 005→{002,003} /
  006→{001,002,005} / 007→{001,004,005,006} / 008→{002,007}。
  全 Unit が自番号より小さい Unit のみに依存する
- **[Question] 7 件の一意帰属**: 判定しきい値 6 件 → Unit 004、距離上限 1 件 → Unit 005。重複・欠落なし
- **責務の抜け（double-negative gap）なし**: 「持たない」と書かれた 6 責務すべてについて、
  引き受け先の Unit が存在することを確認済み
- **UI モック依存の適用**: 画面を実装する Unit（006 / 007）とユーザー入力を永続化する Unit（006）が
  Unit 001 に依存。Unit 003 / 005 は非依存だが、いずれも `ui-mock.md` §1 の趣旨に照らした
  例外理由を明記している

### 外部入力検証

Intent / ユーザーストーリーのレビューと同じ理由（本セッションで Agent ツールが使用禁止）で、
`review-flow.md` 規定のフォールバック（メインエージェントによる同フォーマット検証）を適用した。
全 8 件について指摘の事実関係と技術的正確性を検証し、全件 CONFIRMED と判定したうえで修正した。
却下した指摘は 0 件。
