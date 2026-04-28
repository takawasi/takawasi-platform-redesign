# 宣伝ページ 一覧

`takawasi-social.com` 配下の静的サイト群。各ページは言語別 HTML 力業（`{ja,en}/`）。

| # | ページ | パス | 主目的 |
|---|---|---|---|
| 1 | ServicePortal landing | `/{ja,en}/index.html` | サービス全体ハブ |
| 2 | TBA promo | `/promo/{ja,en}/tba.html` | 「AIに全部やらせたい」 |
| 3 | NovelForge promo | `/promo/{ja,en}/novelforge.html` | 「小説を書きたい」 |
| 4 | ArticleForge promo | `/promo/{ja,en}/articleforge.html` | 「ブログを量産したい」 |
| 5 | BudgetCode promo | `/promo/{ja,en}/budgetcode.html` | 「予算を気にせずコード生成」 |
| 6 | MemForge promo | `/promo/{ja,en}/memforge.html` | 「AIに記憶させたい」 |
| 7 | Takawasi Desktop | `/promo/{ja,en}/takawasi-desktop.html` | 統合デスクトップアプリ |
| 8 | NovelForge App | `/promo/{ja,en}/takawasi-novelforge-app.html` | 特化版（小説） |
| 9 | ArticleForge App | `/promo/{ja,en}/takawasi-articleforge-app.html` | 特化版（記事） |
| 10 | BudgetCode App | `/promo/{ja,en}/takawasi-budgetcode-app.html` | 特化版（コード） |
| 11 | 事業者様 無料相談 | `/consultation/{ja,en}/index.html` | 法人/個人事業主向け CTA |
| 12 | サービスマニュアル | `/docs/{ja,en}/index.html` | 利用ガイド |
| 13 | お問い合わせ | `/legal/contact.html` | 連絡先 |
| 14 | プライバシーポリシー | `/legal/privacy.html` |  |
| 15 | 利用規約 | `/legal/terms.html` |  |
| 16 | 特商法に基づく表記 | `/legal/tokushoho.html` | 法律必須 |

ルート `/index.html`、`/consultation/index.html`、`/docs/index.html` は Accept-Language を見る JS リダイレクト（`/ja/` or `/en/`、デフォルト `/en/`）のみ。

## 共通要素（全ページ共通）

- ヘッダー（00_デザインシステム.md 参照）
- フッター（00_デザインシステム.md 参照）— **特商法/プライバシー/規約/お問い合わせ/事業者様無料相談 CTA を必ず含む**
- 言語切替リンク（ヘッダー右 + フッター下部）
- メタタグ: `<html lang="..">`、`<title>`、`<meta name="description">`、OGP（og:title/description/image/url）、`<link rel="canonical">`、`<link rel="alternate" hreflang="...">`
- robots: `index, follow`（ただし `/consultation/` は `noindex`）
