# BudgetCode プロモ（/promo/{ja,en}/budgetcode.html）

## 概要

- 予算特化コード生成エージェント。実行前見積もり + 上限スライダで「払いすぎない」体験
- ターゲット: 個人開発者、小規模チーム、PoC 短納期
- キャッチ: 「予算を決めて、コードを生成する。」/「Set a budget. Generate code.」

## ページ構成

1. ヘッダー
2. **ヒーロー**: コピー + 「無料で試す」+ 「アプリ DL」
3. **特徴 3 点**:
   - 💰 実行前に見積もり cr 表示
   - 🎚 上限スライダ（1〜500 cr）で「ここまでで止める」
   - 📦 完了成果物は LaunchPad に蓄積、いつでも DL
4. **デモ**: workspace UI スクリーンショット（プロジェクト一覧 / チャット / ワークスペース / 成果物）
5. **使い方 4 ステップ**:
   1. プロジェクト名を決める
   2. やってほしいことをチャットで伝える
   3. 見積もりを確認、上限を決める
   4. 実行 → 成果物を DL
6. **MCP 接続**: Claude.ai connector から `budgetcode_estimate` / `budgetcode_execute` が使える
7. **2 つの使い方**: ブラウザ版（budgetcode.takawasi-social.com） / 特化アプリ
8. **料金**: 42 cr/1M tokens、上限スライダで「予算超過しない」
9. **事業者様 無料相談 CTA**
10. フッター

## バックエンド呼び出し

- ログイン誘導: `https://cg.takawasi-social.com/login.html?next=https://budgetcode.takawasi-social.com/workspace.html`
- アプリ DL: `https://github.com/takawasi/takawasi-budgetcode-app/releases/latest`
- MCP: `https://budgetcode.takawasi-social.com/mcp`

## SEO

- title: 「BudgetCode — 予算特化コード生成 | takawasi-platform」
