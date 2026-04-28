# ServicePortal Landing（takawasi-social.com / ）

## 概要

- 場所: `/portal/{ja,en}/index.html`
- ルート `/index.html` は JS で `/ja/` か `/en/` にリダイレクト（Accept-Language ベース、デフォルト `/en/`）
- 役割: takawasi-platform 全体のハブ。サービス選択 + 料金/マニュアル/相談への導線
- 認証: 不要（ログイン状態は cg_session の有無で簡易判定して右上ボタンを切替）

## ページ構成

### 1. ヘッダー（共通）

- ロゴ「takawasi-platform」
- メインナビ（dropdown: サービス）
- 言語切替 / ログイン or マイページ

### 2. ヒーロー

- メインコピー（例）
  - JA: 「AIに、まかせる。あなたの仕事に、ゆとりを。」
  - EN: "Hand it to AI. Get your time back."
- サブコピー（事業者向けの実利メッセージ。例: 「TBA エンジンが計画から実行までを自動化。あなたは方針を出すだけ」）
- CTA ボタン 2 つ
  - Primary: 「無料で試す」→ CreditGate ログイン（初回 500cr 配布の予定）
  - Secondary: 「事業者様 相談」→ /consultation/{lang}/

### 3. サービスカード一覧

6 サービスをカード並べる:
- TBA Engine（基幹エージェント）→ /promo/{lang}/tba.html
- NovelForge（小説）→ /promo/{lang}/novelforge.html
- ArticleForge（記事）→ /promo/{lang}/articleforge.html
- BudgetCode（コード）→ /promo/{lang}/budgetcode.html
- MemForge（記憶）→ /promo/{lang}/memforge.html
- Takawasi Desktop（統合アプリ）→ /promo/{lang}/takawasi-desktop.html

各カード要素:
- アイコンまたは絵文字
- サービス名
- ワンライン説明
- 「詳しく見る →」リンク

### 4. 特化アプリ紹介（サブセクション）

「ブラウザではなくアプリで使いたい方へ」見出し
- NovelForge App / ArticleForge App / BudgetCode App / Takawasi Desktop の 4 カード
- 各カードから DL ページへ（GitHub Releases リンク含む紹介ページ）

### 5. 料金 / 始め方 セクション

- クレジット制の説明（1 cr ≈ $0.01、LLM 課金は 42 cr/1M tokens）
- 初回ボーナス（あれば）の案内
- 料金詳細リンク → cg.takawasi-social.com /pricing
- 「始める」ボタン → CreditGate ログイン

### 6. 開発者向け（MCP）

- 「Claude.ai connector や独自クライアントから接続可能」
- MCP 対応サービス一覧（TBA Engine / BudgetCode / LaunchPad / MemForge / SI Bridge）
- 開発者ドキュメントリンク → /docs/{lang}/

### 7. 事業者様 無料相談 CTA バナー（緑グラデ）

- 「業務に合わせた構成を一緒に設計します」
- 「相談する →」→ /consultation/{lang}/

### 8. フッター（共通）

## バックエンド呼び出し

| 動作 | エンドポイント |
|---|---|
| ログイン状態判定（任意） | `GET https://cg.takawasi-social.com/api/me`（401 なら未ログイン） |
| 「無料で試す」 | `https://cg.takawasi-social.com/login.html?next=https://takawasi-social.com/{lang}/` 遷移 |
| 「事業者様 相談」 | `/consultation/{lang}/` 遷移 |

## 状態と遷移

- 未ログイン: 右上「ログイン」ボタン
- ログイン済: 右上「マイページ」ボタン → `https://launchpad.takawasi-social.com/mypage.html`
- 言語切替: クリックで対応する言語パスに遷移、選択は localStorage に保持

## SEO

- タイトル: 「takawasi-platform — AIエージェント基盤 + 特化アプリ群」
- description: 1〜2 文でサービス全体を要約
- OGP: hero ビジュアル、ja/en 別画像
- canonical: 自身、hreflang で ja↔en を相互参照

## 注意

- ヒーローのコピーは takawasi 自身がカジュアル系で書きがち。「俺の」「お前の」のような直接性は出しすぎないが、企業サイト的な堅さも避ける。中庸の事業者向けトーン
- 「言われたことしかやらない」「契約文化」のような内輪語は使わない
- 料金体系を曖昧にしない。「使った分だけ」「初回○○ cr プレゼント」のように具体数字で
