# サービスマニュアル（/docs/{ja,en}/index.html）

## 概要

- サービス全体の使い方ハブ。各サービスの「最初の 5 分」「よくある質問」を集約
- ルート `/docs/index.html` は Accept-Language 振り分け
- ターゲット: 新規ユーザ + 既存ユーザの参照
- 認証不要（公開ページ）

## ページ構成

1. **ヘッダー**（共通）
2. **タイトル**: 「サービスマニュアル」/「Service Manuals」
3. **目次**（左サイドバー or 上部アンカーリンク）:
   - はじめに
   - アカウント・クレジット
   - TBA Engine
   - NovelForge
   - ArticleForge
   - BudgetCode
   - MemForge
   - LaunchPad
   - 各特化アプリ
   - MCP 接続（Claude.ai connector）
   - トラブルシューティング
   - よくある質問
4. **各セクション**:
   - 概要 1 段落
   - 最初の 5 分（最低限の手順）
   - スクリーンショット or 図
   - 詳細リンク（プロモページ or 外部 GitHub README）
5. **アカウント・クレジット**:
   - CreditGate ログイン手順
   - 残高購入（Stripe）
   - クレジット計算（42 cr/1M tokens）
   - API キー発行（developer page）
6. **MCP 接続**:
   - Claude.ai connector への登録手順（OAuth フロー）
   - MCP 対応サービス一覧と URL
7. **トラブルシューティング**:
   - ログイン loop
   - 429 / 402 が出る
   - 成果物が見えない（LaunchPad 私的のみ仕様）
8. **よくある質問**:
   - 商用利用可？
   - 解約したい
   - データ削除依頼
9. **事業者様 無料相談 CTA**
10. **フッター**

## バックエンド呼び出し

- なし（静的ページ）。スクリーンショットは静的アセット

## SEO

- title: 「サービスマニュアル | takawasi-platform」
- description: 各サービスの最初の 5 分ガイド
- robots: `index, follow`

## 注意

- 各サブセクション、長くなりすぎたら別ページに分割可（現状は単一ページでよい）
- スクリーンショットは PNG/WebP、`<img>` には alt 必須
- 「最初の 5 分」を強調（読了負担を下げる）
