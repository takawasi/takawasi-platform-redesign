# ArticleForge（articleforge.takawasi-social.com）

## 概要

- 記事執筆 SPA。NovelForge と同型構造。**カテゴリ階層 + タグ管理** が違い
- beat_type: `intro / body / example / conclusion`（旧 narrator 系も互換）
- 認証: `cg_session` 必須

## 画面構成

3 panel（モバイルはタブ切替）:
- **左: カテゴリツリー + タグフィルタ**
- **中: チャット（goal_spec / 生成）+ プレビュー**
- **右: 記事エディタ（段落単位）+ タグ編集**

未認証時は landing（バッジ + 「ログイン」CTA）。

### サイドバー（左）

- 「+ 新規カテゴリ」ボタン
- カテゴリツリー（折り畳み、ネスト対応）
- タグクラウド or タグ検索ボックス
- 下部: 残高 + 購入リンク

### センターパネル

- NovelForge と同型（ブランク状態 → goal_spec 対話 → 生成中 SSE → 編集）
- 構成テンプレ表示（intro/body×N/example×N/conclusion）

### 右パネル

- 記事エディタ（段落単位 = beat 単位）
- 各段落: type + content + 「承認 / 再生成 / 削除」
- タグ編集 UI（複数選択 + 新規タグ追加）
- カテゴリ移動 UI（ドロップダウン）

## バックエンド呼び出し

| 動作 | エンドポイント |
|---|---|
| 認証 | `GET /api/me` |
| 残高 | CG `/api/credits/balance` |
| カテゴリ作成 | `POST /api/goal-spec/category/create` |
| カテゴリ一覧 | `GET /api/goal-spec/category/list` |
| カテゴリ配下 doc | `GET /api/goal-spec/category/{id}/docs` |
| タグ更新 | `POST /api/goal-spec/tags/{doc_id}` body `{ "tags": ["..."] }` |
| タグ検索 | `GET /api/goal-spec/by-tag/{tag}` |
| その他（goal_spec / 生成 / doc / import） | NovelForge と同形式（パス先頭が `/api/` で同名） |
| TBA SSE | `POST https://engine.takawasi-social.com/api/tba/chat/stream` body 内 `service: "articleforge"` |

## 状態管理 / エラー処理 / モバイル

- NovelForge と同方針

## アプリ DL バナー

- ログイン後 1.5 秒で表示
- localStorage `af-app-promo-dismissed-v1`
- 文言: 「デスクトップアプリで集中執筆 →」 リンク先: `/promo/{lang}/takawasi-articleforge-app.html`

## SEO

- title: 「ArticleForge — 記事エージェント」
