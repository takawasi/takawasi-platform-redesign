# BudgetCode App プロモ（/promo/{ja,en}/takawasi-budgetcode-app.html）

## 概要

- BudgetCode 特化デスクトップアプリ。4 panel: プロジェクト一覧 / エージェントチャット / ワークスペース / 成果物
- 予算 top bar 常駐（残高 + 実行上限スライダ 1〜500 cr）
- TBA service="budgetcode" 固定、LaunchPad API プロキシ内蔵
- ターゲット: 個人開発者、PoC 制作、コードを「予算で区切って試す」用途
- キャッチ: 「予算を決めて、コードを生成する。」/「Set a budget. Generate code.」

## ページ構成

1. ヘッダー
2. **ヒーロー**: コピー + 「DL」4 OS ボタン
3. **特徴**:
   - 予算 top bar（残高 + 上限スライダが常駐）
   - 4 panel
   - LaunchPad 成果物パネル内蔵
   - CreditGate OAuth 継承
4. **DL ボタン群**: macOS arm64/x64 / Windows / Linux
5. **インストール手順**: Gatekeeper / SmartScreen
6. **使い方 4 ステップ**: プロジェクト作成 → チャット指示 → 見積 + 上限決定 → 実行
7. **ブラウザ版との違い表**
8. **事業者様 無料相談 CTA**
9. フッター

## バックエンド呼び出し

- DL: `https://github.com/takawasi/takawasi-budgetcode-app/releases/latest`

## SEO

- title: 「BudgetCode アプリ — 予算特化コード生成 | takawasi-platform」
