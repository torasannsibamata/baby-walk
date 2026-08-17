# Construction Phase 進捗管理

## Unit 一覧

| Unit | 名前 | 状態 | 依存する Unit | 開始日 | 完了日 |
|------|------|------|-------------|--------|--------|
| 001 | UI モック承認 | 未着手 | なし | - | - |
| 002 | アプリ基盤 | 未着手 | 001 | - | - |
| 003 | API キー保護プロキシ | 未着手 | なし | - | - |
| 004 | 推薦ドメイン層 | 未着手 | 002 | - | - |
| 005 | データ取得層 | 未着手 | 002, 003 | - | - |
| 006 | 場所選択と月齢設定 | 未着手 | 001, 002, 005 | - | - |
| 007 | 推薦画面 | 未着手 | 001, 004, 005, 006 | - | - |
| 008 | 配布 | 未着手 | 002, 007 | - | - |

## 現在の Unit

未着手（Unit 001 から開始する）

## 着手順の推奨

001 → 002 と 003 を並行 → 004（002 完了後すぐ / 003 と並行可）→ 005 → 006 → 007 → 008

## Unit 001 の特記事項【重要】

- **この Unit ではコードを書かない**。成果物は論理設計・モック HTML・承認記録のみ
- **承認は `automation_mode=semi_auto` でも自動承認の対象外**
  （`skills/aidlc/steps/common/ui-mock.md` §8）。ユーザーの明示的な発話で取得し、
  原文のまま Unit 定義に記録する
- モック提示前に、要素の重なり・遮蔽・はみ出しを**数値で**検証する（同 §6）。
  「目視で問題なさそう」は検証として認めない
- 描く状態のバリエーション 11 件は Unit 定義の表を参照する

## Construction Phase で確定させる Intent の [Question]

| # | 未確定事項 | 確定する Unit |
|---|-----------|-------------|
| 1 | 月齢帯の区切りと各帯の適温レンジ・推奨滞在時間 | 004 |
| 2 | 大気質各パラメータ（PM2.5 / PM10 / O3 / NO2）のしきい値 | 004 |
| 3 | UV インデックス・風速・降水確率・相対湿度のしきい値 | 004 |
| 4 | 複数因子から 1 つの区分を導く合成規則（既定 worst-wins） | 004 |
| 5 | 進行中スパイクを何時間先まで伝播させるか | 004 |
| 6 | 大気質の現在値（latest）の鮮度上限 | 004 |
| 7 | 最寄り観測局の距離上限 | 005 |

いずれも**出典を設計書に記録した上で確定させる**（独自判断で数値を作らない）。

## 再開時に読み込むファイル

- `skills/aidlc/SKILL.md`
- `skills/aidlc/steps/common/rules-core.md`
- `skills/aidlc/steps/construction/index.md`
- `skills/aidlc/steps/common/ui-mock.md`（Unit 001 実行時）
- `.aidlc/rules.md`
- `.aidlc/cycles/v0.1.0/requirements/intent.md`
- 着手する Unit の定義ファイル

## コンテキスト保持必須情報

```text
[AI-DLC Context]
- Cycle: v0.1.0
- Phase: Construction
- Current Unit: 001（UI モック承認）未着手
- Completed Units: なし
- Next Action: Unit 001 Phase 1（論理設計: 画面インベントリ・画面遷移・UI 決定事項 D-n）
- Automation Mode: semi_auto
```
