# CreditGate（cg.takawasi-social.com）

## 概要

- 認証 + 課金 + API キー発行のハブ。全サービスの起点
- 構成画面: ログイン / メインダッシュボード / 料金 / 購入 / 履歴 / 報酬 / 開発者ページ
- 全サブドメイン横断 cookie の発行元。**ログイン UX は全体の入り口、最重要**

## 画面一覧

| 画面 | パス | 認証 |
|---|---|---|
| ログイン | `/login.html` | 不要 |
| メインダッシュボード | `/index.html` | Cookie |
| 料金 | `/pricing.html`（or `/index.html#pricing`） | 不要 |
| 購入 | `/purchase.html`（Stripe checkout 起点） | Cookie |
| 履歴 | `/history.html` | Cookie |
| 報酬 / Earn | `/earn.html` | Cookie |
| 開発者 / API キー | `/developer.html` | Cookie |

## 1. ログイン画面（/login.html）

要素:
- ロゴ + キャッチ「takawasi-platform にログイン」
- 「Google でログイン」ボタン（Google ブランドガイドライン準拠）
- プライバシーポリシー / 利用規約リンク
- 戻り先指定: `?next=<url>` を URL パラメータで受けて OAuth コールバック後に戻す
- 言語切替

バックエンド:
- `GET /api/auth/google/start?next=<url>` → Google OAuth リダイレクト
- コールバックは `GET /api/auth/google/callback`（自動処理、Cookie セット → next にリダイレクト）

注意:
- リダイレクトループ防止: `next` の同一オリジン or サブドメイン制限
- Cookie がブロックされている場合のヒント表示

## 2. メインダッシュボード（/index.html）

要素:
- ヘッダー: ロゴ + ナビ（料金 / 履歴 / API キー / 報酬） + 言語切替 + アバター + ログアウト
- ヒーロー: 「こんにちは、{name} さん」+ 残高大きく表示
- 残高カード: 数値 + 単価注釈（「1 cr ≈ $0.01」）+ 「クレジットを購入」CTA
- 推奨アクション: 「初回利用なら NovelForge / BudgetCode / TBA を試す」リンクカード
- 直近利用履歴（5 件）+ 「もっと見る」→ /history.html
- フッター（共通）

バックエンド:
- `GET /api/me`
- `GET /api/credits/balance?user_id=<uid>`
- `GET /api/credits/history?user_id=<uid>&limit=5`

## 3. 料金画面（/pricing.html）

要素:
- 単価説明（1 cr ≈ $0.01）
- LLM 換算（DS V4 Flash 基準 ×2 = 42 cr/1M tokens）
- プラン一覧（例: 500 cr / 2,000 cr / 10,000 cr / カスタム）
- 各プランの「購入」ボタン → Stripe checkout
- 法人 / 大量購入の相談 → /consultation/{lang}/

バックエンド:
- `GET /api/credits/pricing`（プラン定義動的取得）
- `POST /api/stripe/checkout` → Stripe URL に redirect

## 4. 購入完了 / 失敗画面

- Stripe からの戻り URL（成功 / キャンセル）
- 成功: 「ご購入ありがとうございました」+ 残高再取得 + ダッシュボード戻り
- 失敗 / キャンセル: 「お支払いがキャンセルされました」+ 再試行リンク

## 5. 履歴画面（/history.html）

要素:
- フィルタ: 期間 / 種別（購入 / 消費 / 報酬）
- テーブル: 日時 / 種別 / 金額 cr / 商品（efsc / memforge 等）/ 残高
- ページネーション or 無限スクロール

バックエンド:
- `GET /api/credits/history?user_id=<uid>&from=<>&to=<>&type=<>`

## 6. 報酬画面（/earn.html）

要素:
- 報酬獲得方法（紹介 / 招待 / 初回ボーナス等、現状の運用に合わせて）
- 獲得済み報酬一覧
- 「招待リンクをコピー」（あれば）

バックエンド:
- 既存 reward grant API を使用（詳細は handler/credits.go 参照）

## 7. 開発者 / API キー画面（/developer.html）

要素:
- API キー一覧（マスク表示、コピー可、失効ボタン）
- 「新規発行」ボタン → モーダルで名前入力 → 発行された平文キー表示（一度きり）
- MCP 接続例コードスニペット（curl / Claude.ai connector / Python）
- ドキュメントリンク → /docs/{lang}/

バックエンド:
- `GET /api/keys`
- `POST /api/keys` body: `{ "name": "..." }` レスポンス: `{ "key": "key_xxx", "id": "..." }`
- `DELETE /api/keys/{id}`

## サイドバー

CreditGate 内では使用しない（タブナビ + ヘッダーで完結）。

## 共通要素

- 残高表示: 全画面ヘッダーに常駐
- 言語切替: 全画面、フッター + ヘッダー
- フッター（共通、特商法/プライバシー/規約/お問い合わせ/事業者様無料相談 含む）
- エラー時: トースト通知

## バリデーション・例外

- ログイン未済で内部画面にアクセス → /login.html?next=<元URL>
- API キー発行: 名前必須（空文字エラー）
- Stripe checkout: ネットワーク失敗時に「再試行」ボタン

## SEO

- /login.html: `noindex`
- /pricing.html: `index, follow`
- 他: 認証必須なので `noindex`
