# BudgetCode Workspace（budgetcode.takawasi-social.com/workspace.html）

## 概要

- 予算特化コード生成エージェントのメイン UI。**4 panel workspace**
- 予算 top bar 常駐（残高 + 実行上限スライダ 1〜500 cr）
- TBA SSE で実行
- 認証: `cg_session` 必須

## 画面構成

```
+-----------------------------------------------------------+
| 予算 top bar: 残高 1234 cr | 上限スライダ [====|----] 100cr | 実行ボタン |
+-----------------------------------------------------------+
| 左         | 中央              | 右上          | 右下           |
| プロジェクト | エージェントチャット | ワークスペース   | 成果物         |
| 一覧       | (TBA SSE)        | (実行ログ + ターン) | (LaunchPad)    |
+-----------------------------------------------------------+
```

モバイルは縦スタック + タブ切替。

### 1. 予算 top bar（常駐）

- 残高: 大きめ + 単価注釈
- 上限スライダ: 1〜500 cr、ステップ 1（or対数スケール）
- 「見積もり」ボタン: 現在の指示で見積もり実行 → 数値表示
- 「実行」ボタン: 上限内で TBA 実行
- 残高低下時（< 100 cr）警告色

### 2. 左: プロジェクト一覧

- 「+ 新規プロジェクト」ボタン → モーダルで名前入力
- 一覧（降順）: name + ラン回数 + updated_at
- クリックで他 panel にロード
- 検索ボックス（名前フィルタ）

### 3. 中央: エージェントチャット

- TBA SSE 経由
- 中間段の表示（Plan / Execute / Cardize 等）
- token streaming 表示
- 入力欄: テキストエリア + 「実行」ボタン（top bar の実行と兼ねるか分離）
- 過去履歴: スクロール上で表示

### 4. 右上: ワークスペース（実行ログ + ターン）

- ターン一覧（タブ切替）
  - 入力 / 出力 / ツール呼出履歴 / 段ログ
- 検索 / フィルタ
- ターンクリックで詳細表示

### 5. 右下: 成果物（LaunchPad）

- 現プロジェクトに紐づく artifact 一覧
- ファイルツリー
- クリックで内容プレビュー
- 「DL」ボタン（signed URL 経由）

## バックエンド呼び出し

| 動作 | エンドポイント |
|---|---|
| 認証 | `GET /api/me` |
| 残高 | CG `/api/credits/balance` |
| プロジェクト一覧 | `GET /api/projects/list` |
| 状態取得 | `GET /api/state` |
| ログ取得 | `GET /api/logs?project=<id>` |
| ターン履歴 | `GET /api/turns?project=<id>` |
| ファイル一覧 | `GET /api/files?project=<id>` |
| 見積もり | `POST /api/estimate` body `{ "prompt": "...", "modules": {...} }` |
| 実行（TBA SSE proxy） | `POST /api/run` （内部で TBA に proxy） |
| チャット履歴 | `POST /api/chat/history` |
| チャットリセット | `POST /api/chat/reset` |
| LaunchPad 一覧 | `GET https://launchpad.takawasi-social.com/api/list` |
| LaunchPad ツリー | `GET .../api/tree?service=budgetcode&run=<r>` |
| LaunchPad DL | `GET .../api/download?path=<p>` |

## 上限スライダ動作

- スライダ値を localStorage `bc-budget-cap` で保持
- 「実行」押下時: 見積もり呼出 → 上限超過なら警告モーダル
- 残高 < 上限の場合: 残高を上限とする（自動クリップ）
- 実行中: 累積消費を表示、上限超過で自動停止指示

## 見積もり表示

- `/api/estimate` レスポンスを表示:
  - phase1_cr / phase2_cr / phase3_cr 内訳
  - total_cr 合計
  - usd_equivalent 参考表示
- 上限と比較して赤/緑

## エラー処理

- 401 / 402 / 429 / 5xx: 共通方針（_index.md 参照）
- TBA SSE 接続切断: 自動再接続 3 回

## アプリ DL バナー

- ログイン後 1.5 秒で表示
- localStorage `bc-app-promo-dismissed-v1`
- リンク先: `/promo/{lang}/takawasi-budgetcode-app.html`

## モバイル

- 4 panel → 縦スタック or タブ
- 予算 top bar はモバイルでも常駐（コンパクト表示）

## SEO

- workspace.html: `noindex`（認証必須）
- ランディング（あれば /index.html）: `index, follow`、概要 + 「ログインして始める」
