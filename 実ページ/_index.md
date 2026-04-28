# 実ページ 一覧

各サブドメインで動くアプリ UI。**認証 / 状態保持 / SSE などの動的要素あり**。

| # | サービス | サブドメイン | 主 UI |
|---|---|---|---|
| 1 | CreditGate | cg.takawasi-social.com | login / dashboard / pricing / purchase / history / earn / developer |
| 2 | NovelForge | novelforge.takawasi-social.com | SPA shell（一覧 + チャット + 編集 + シリーズ） |
| 3 | ArticleForge | articleforge.takawasi-social.com | SPA shell（一覧 + チャット + 編集 + カテゴリ/タグ） |
| 4 | BudgetCode | budgetcode.takawasi-social.com | workspace（4 panel: プロジェクト / チャット / ログ + ターン / 成果物） |
| 5 | LaunchPad | launchpad.takawasi-social.com | mypage（artifact list/tree/download/review） |
| 6 | MemForge | memforge.takawasi-social.com | landing + 認証後 MCP 接続情報 |

## 全実ページ共通

- ヘッダー: サービス名 + 残高表示 + マイページ + ログアウト
- 認証: `cg_session` cookie 必須。401 なら CreditGate ログインへ誘導
- 残高: ヘッダーに常時表示、`GET https://cg.takawasi-social.com/api/credits/balance?user_id=<uid>`（または `/api/me` で uid 取得後）
- 残高低下時: 黄色く点滅 → クリックで /pricing へ
- 残高 0 時: 「クレジット不足、購入してください」モーダル + /pricing 誘導
- エラーハンドリング: 402 → /pricing 誘導 / 401 → ログイン誘導 / 5xx → 「一時的なエラー、再試行してください」

## 共通サイドバー（アプリ系で使用）

- 折り畳み可能（00_デザインシステム.md 参照）
- 下部: 残高表示 + 「クレジット購入」 + 「マイページ」 + ログアウト

## 凍結サービス（対象外）

- HTML Editor（htmleditor.takawasi-social.com）— 新規受付停止、メニューから削除済
- StructLink（structlink.takawasi-social.com）— 同上
