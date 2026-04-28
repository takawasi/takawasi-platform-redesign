# NovelForge（novelforge.takawasi-social.com）

## 概要

- 小説執筆 SPA。ブラウザ版本体（特化アプリは別 repo）
- シリーズ階層 + Wave 一括生成 + beat 単位編集
- 認証: `cg_session` 必須

## 画面構成（SPA shell）

3 panel レイアウト推奨（モバイルはタブ切替）:
- **左: シリーズ + 作品一覧** （サイドバー）
- **中: チャット（goal_spec / 生成指示）** + プレビュー切替
- **右: ドキュメントエディタ + beat 編集**

未認証時は landing 表示（バッジ + 「ログインして始める」CTA）。

### ヘッダー

- ロゴ「NovelForge」
- 残高表示
- マイページリンク（LaunchPad）
- ログアウト

### サイドバー（左）

- 「+ 新規シリーズ」ボタン
- シリーズツリー（折り畳み）
  - シリーズ A
    - 作品 1
    - 作品 2
  - シリーズ B
- 作品クリックでセンター + 右パネルにロード
- 下部: 残高 + クレジット購入リンク

### センターパネル

- **状態 1: 未着手** → ブランク原則: 「どんな小説を書きますか？」プロンプト + 例 3 つ
- **状態 2: goal_spec 対話中** → AI とのチャット履歴 + 入力欄
- **状態 3: 生成中** → SSE で beat が逐次表示、進捗バー
- **状態 4: 編集中** → ドキュメントプレビュー
- 上部タブ: 「対話 / プレビュー / 履歴」

### 右パネル（編集）

- ドキュメントエディタ（beat 単位）
- 各 beat: type（narrator/dialogue/action/scene_change）+ content + 「承認」「再生成」「削除」ボタン
- 「Wave 一括生成」ボタン（次の数 beat を一気に）
- 「Import」ボタン: 既存テキスト取り込み

## バックエンド呼び出し

| 動作 | エンドポイント |
|---|---|
| 認証チェック | `GET /api/me`（401 → CG ログイン誘導） |
| 残高 | `GET https://cg.takawasi-social.com/api/credits/balance?user_id=<uid>` |
| シリーズ一覧 | `GET /api/goal-spec/series/list` |
| シリーズ作成 | `POST /api/goal-spec/series/create` body `{ "title": "...", "description": "..." }` |
| シリーズ配下 doc | `GET /api/goal-spec/series/{id}/docs` |
| goal_spec 開始 | `POST /api/goal-spec/start` body `{ "series_id": "...", "initial_input": "..." }` |
| goal_spec 続き | `POST /api/goal-spec/continue` body `{ "session_id": "...", "input": "..." }` |
| 生成開始 | `POST /api/generate/start` body `{ "doc_id": "..." }` |
| beat 承認 | `POST /api/generate/accept-beat` body `{ "doc_id": "...", "beat_id": "..." }` |
| 再生成 | `POST /api/generate/regenerate` body `{ "doc_id": "...", "beat_id": "..." }` |
| doc 取得 | `GET /api/doc/{id}` |
| import | `POST /api/import` body `{ "title": "...", "text": "..." }` |
| TBA 経由 SSE | `POST https://engine.takawasi-social.com/api/tba/chat/stream` body 内 `service: "novelforge"` |

## 状態管理

- session_id を localStorage で保持（goal_spec 続き用）
- 未保存変更の警告（編集中に画面遷移しようとしたら confirm）
- 自動保存: 編集 5 秒後 or blur 時

## エラー処理

- 401: CG ログイン誘導
- 402: 「クレジット不足です。購入してください」モーダル + /pricing リンク
- 5xx: トースト「一時エラー、再試行してください」+ リトライボタン
- SSE 接続切断: 自動再接続 3 回まで

## モバイル

- 3 panel → タブ切替（一覧 / チャット / 編集）
- ハンバーガーメニュー
- ボトムナビでタブ切替

## アプリ DL バナー

- ログイン後 1.5 秒で表示（既存 `initAppPromoBanner()` 同等）
- localStorage `nf-app-promo-dismissed-v1` で dismiss 状態保持
- 文言: 「デスクトップアプリで集中執筆 →」 リンク先: `/promo/{lang}/takawasi-novelforge-app.html`

## SEO

- /: `index, follow`（landing）
- 認証必須画面: `noindex`
- title: 「NovelForge — 小説エージェント」
