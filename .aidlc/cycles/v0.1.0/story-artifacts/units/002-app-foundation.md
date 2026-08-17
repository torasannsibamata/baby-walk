# Unit: アプリ基盤

## 概要

Flutter プロジェクトの骨格を作り、リリース制約を**前倒しで検証**する Unit。
`applicationId` や i18n の土台のように、後から変えると影響範囲が広い決定をここで確定させる。

`.aidlc/rules.md` カスタムワークフローの「リリース制約の前倒し検証」に対応する Unit であり、
`flutter build apk --release` を 1 回通して merged manifest とサイズを確認するところまでを含む。

## 含まれるユーザーストーリー

- ストーリー 11: 日本語でも英語でも使える（**土台のみ**。各画面の文言は各画面 Unit で追加）
- ストーリー 13: 待たされずに起動する（計測基盤と基準端末の確定）
- ストーリー 12: ストアを介さずにインストールできる（**`applicationId` と release ビルド疎通のみ**。
  Releases 公開と README は Unit 008）

## 責務

- リポジトリ構成の確定: `app/`（Flutter）と `proxy/`（Cloudflare Workers）の分離
- Flutter プロジェクト生成、`analysis_options.yaml`（`flutter_lints`）適用
- `applicationId` を `io.github.torasannsibamata.babywalk` に設定
- 層構成のディレクトリ作成（`lib/domain/` / `lib/data/` / `lib/ui/`）と、
  **`lib/domain/` が Flutter / 状態管理 / HTTP / DB に依存しないことを強制するテスト**の設置
- i18n 土台: ARB による `ja` / `en` の解決と英語フォールバック
- `flutter build apk --release`（arm64-v8a split）を通し、merged manifest の権限と APK サイズを確認
- 起動時間の計測手順の確立（`flutter run --profile --trace-startup`）と基準端末の記録

## 境界

- 推薦ロジックを書かない（Unit 004）
- API 通信を書かない（Unit 005）
- 画面を作らない（Unit 006 / 007）。プレースホルダ 1 画面までとする
- プロキシのコードを書かない（Unit 003）

## 依存関係

### 依存する Unit

- Unit 001: UI モック承認（依存理由: 画面構成が確定していないとディレクトリ構成と
  i18n キーの粒度を決められない。`.aidlc/rules.md` C-7 により画面実装は承認後）

### 外部依存

- Flutter 3.44.9 stable / JDK Temurin 21 / Android SDK
- `flutter_lints`

## 非機能要件（NFR）

- **パフォーマンス**: 骨格状態で `flutter build apk --release` が通り、APK サイズが
  15 MB の上限に対して余裕があること（Intent S-3 の前倒し確認）
- **セキュリティ**: 実行時パーミッションが merged manifest 上で 0 件であること（Intent S-2）
- **保守性**: `flutter analyze` が warning 0（Intent S-8）
- **可搬性**: `pubspec.lock` をコミットし、clone 直後に `flutter test` が通ること

## 技術的考慮事項

- **`.gitignore` の Android パスは `**/android/...` に修正済み**（Flutter プロジェクトが
  `app/` 配下に来るため）。Unit 完了時に実際に除外が効いているか確認する
- 依存追加時は `.aidlc/rules.md`「使用ライブラリ・フレームワークの制約」に従い、
  用途・メンテナンス状況・却下した代替案を設計書に記録する。`flutter pub deps --no-dev` で
  実行時依存グラフを確認する
- ARB のキー命名規則をここで決める。件数を含む文言は ICU 複数形で定義し、文字列連結を禁止する

## 関連Issue

- なし

## 実装優先度

High

## 見積もり

Phase 1（設計）+ Phase 2（実装）。release ビルドの初回疎通で
Android SDK / JDK 周りの環境問題が出る可能性を織り込む。

---
## 実装状態

有効値: 未着手 | 進行中 | 完了 | 取り下げ

- **状態**: 未着手
- **開始日**: -
- **完了日**: -
- **担当**: -
- **エクスプレス適格性**: -
- **適格性理由**: -
