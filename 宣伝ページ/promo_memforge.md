# MemForge プロモ（/promo/{ja,en}/memforge.html）

## 概要

- AI に「記憶」を持たせる SaaS。MCP 経由で Claude.ai connector / 独自クライアントから接続。card 単位 + Curator による自動分類
- ターゲット: Claude.ai ヘビーユーザ、AI ワークフローを横断記憶させたい人、claude.ai connector 試したい開発者
- キャッチ: 「AIに、記憶させる。」/「Give your AI a memory.」

## ページ構成

1. ヘッダー
2. **ヒーロー**: コピー + 「接続する」CTA
3. **特徴 3 点**:
   - 🧠 card 単位の長期記憶
   - 🔍 FTS5 全文検索 + Curator による自動カテゴリ分類
   - 🔗 MCP Streamable HTTP 対応（Claude.ai connector 対応）
4. **接続情報セクション**（要：認証後に MCP エンドポイントと API キー取得手順を表示）:
   - エンドポイント: `https://memforge.takawasi-social.com/mcp`
   - 認証方法: API キー（CG developer page で発行）
   - Claude.ai connector 設定例（OAuth フロー説明）
5. **使い方ステップ**:
   1. CreditGate でログイン
   2. developer page で API キー発行
   3. Claude.ai or 独自クライアントで MCP 接続
6. **料金**: クレジット制（write/read 単位で消費、quota あり）
7. **事業者様 無料相談 CTA**
8. フッター

## バックエンド呼び出し

- ログイン: `https://cg.takawasi-social.com/login.html?next=https://memforge.takawasi-social.com/`
- 認証チェック: `GET /api/me`（cg.takawasi-social.com）
- 認証済表示切替: ログイン状態で MCP 接続情報を表示、未ログインは「ログインしてください」

## SEO

- title: 「MemForge — AIに記憶を | takawasi-platform」
