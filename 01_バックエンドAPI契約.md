# 01. バックエンド API 契約（横断辞書）

各ページが呼ぶエンドポイントの正解辞書。フロント側はこの契約に従って実装する。本ファイルに**ない**エンドポイントは呼ばない。仕様変更が必要な場合は本ファイルの更新申請が先。

## サブドメイン一覧（本番）

| サブドメイン | サービス | ポート（VPS local） |
|---|---|---|
| `takawasi-social.com` | portal（静的） + `/api/contact` + `/api/contact/health` | 80/443 (nginx) → :8555 (contact-form) |
| `cg.takawasi-social.com` | CreditGate | :8500 |
| `engine.takawasi-social.com` | TBA Engine（API + MCP） | :8430 |
| `novelforge.takawasi-social.com` | NovelForge | :8300 |
| `articleforge.takawasi-social.com` | ArticleForge | :8301 |
| `budgetcode.takawasi-social.com` | BudgetCode + MCP | :9000 |
| `launchpad.takawasi-social.com` | LaunchPad + MCP | :8420 |
| `bridge.takawasi-social.com` | SI Bridge（個人用、フロントは触らない） | :8766 |
| `memforge.takawasi-social.com` | MemForge SaaS（同バイナリ別 unit） | :8770 |

凍結: `htmleditor.takawasi-social.com` (:8421) / `structlink.takawasi-social.com` (:8800) — 新フロントから導線を張らない。

## 認証の前提

### CreditGate Cookie 認証

- 名前: `cg_session`
- 形式: HttpOnly / Secure / SameSite=Lax / domain=`.takawasi-social.com` / Path=`/`
- 中身: JWT（Google OAuth 後にセッション JWT 発行、サブが Google account ID）
- 有効期限: サーバ側設定（長め）

全サブドメインで `cg_session` を共有しているため、CreditGate でログインすれば NovelForge / ArticleForge / BudgetCode / LaunchPad / MemForge が即座に認証通る。

### API キー認証

- 開発者向け: CreditGate の `static/creditgate/developer.html` で発行
- ヘッダー: `X-User-Key: key_xxxx...` または `Authorization: Bearer key_xxxx...`
- 主に MCP / API 直叩き用

### 共通: 認証失敗時

- HTTP 401 を返す。フロントは CreditGate ログインページ `https://cg.takawasi-social.com/login.html` への誘導を出す
- リダイレクトループ防止のため、`?next=<url>` を付けて戻し先を指定

---

## CreditGate API（cg.takawasi-social.com）

### 認証 / セッション

| メソッド | パス | 用途 | 認証 |
|---|---|---|---|
| GET | `/login.html` | ログイン画面 | 不要 |
| GET | `/api/auth/google/start?next=<url>` | Google OAuth 開始 | 不要 |
| GET | `/api/auth/google/callback` | OAuth コールバック | 不要 |
| POST | `/api/auth/logout` | ログアウト（cg_session 削除） | Cookie |
| GET | `/api/me` | 現在のユーザ情報 | Cookie or Bearer |

`/api/me` レスポンス例:
```json
{
  "user_id": "google_xxx",
  "email": "...",
  "name": "...",
  "avatar_url": "..."
}
```

### クレジット

| メソッド | パス | 用途 | 認証 |
|---|---|---|---|
| GET | `/api/credits/balance?user_id=<uid>` | 残高照会 | Bearer (X-CreditGate-Key) |
| POST | `/api/credits/check` | 残高 ≥ amount 判定 | Bearer |
| POST | `/api/credits/consume` | 消費（allow_overdraft 任意） | Bearer |
| GET | `/api/credits/history?user_id=<uid>` | 取引履歴 | Bearer |
| GET | `/api/credits/pricing` | 料金プラン | 不要 |

`/api/credits/balance` レスポンス例:
```json
{ "balance": 1234 }
```

`/api/credits/consume` リクエスト:
```json
{
  "user_id": "google_xxx",
  "amount": 42,
  "product": "efsc",
  "description": "TBA execution",
  "allow_overdraft": true
}
```

レスポンス:
```json
{ "success": true, "balance": 1192 }
```

### 購入 / Stripe

| メソッド | パス | 用途 |
|---|---|---|
| POST | `/api/stripe/checkout` | Stripe checkout session 生成 |
| POST | `/api/stripe/webhook` | Stripe webhook 受信 |

### 開発者 / API キー

| メソッド | パス | 用途 |
|---|---|---|
| GET | `/api/keys` | API キー一覧 |
| POST | `/api/keys` | 新規発行 |
| DELETE | `/api/keys/{id}` | 失効 |

### 補足: クレジット単価（フロント表示用）

- 単位: 1 cr = $0.01 相当（CRPerDollar = 100）
- LLM 課金: DS V4 Flash 基準 ×2 = 42 cr / 1M tokens（モデル不問の総トークン換算）
- 真実所在: `internal/tba/cli/pricing.go`（フロントは `/api/credits/pricing` を呼んで動的取得を推奨）

---

## TBA Engine API（engine.takawasi-social.com）

`cg_session` Cookie か `Authorization: Bearer <key>` で認証。

| メソッド | パス | 用途 |
|---|---|---|
| GET | `/health` | ヘルスチェック |
| POST | `/api/tba/chat` | 同期 chat（JSON 一発返答） |
| POST | `/api/tba/chat/stream` | SSE chat（中間段 + token 単位 + done credits） |
| POST | `/mcp` | MCP Streamable HTTP（`tba_execute` ツール） |

### `/api/tba/chat/stream` SSE フォーマット

イベント種別:
- `data: {"type":"stage","stage":"plan","content":"..."}`  中間段の中身
- `data: {"type":"token","content":"..."}`  段6（最終出力）の token streaming
- `data: {"type":"done","credits":42,"total_tokens":1234}`  完了通知

フロントは EventSource ではなく fetch + ReadableStream で受ける（POST + body 必要のため）。

### TBA Engine routing 経由

`engine.takawasi-social.com/api/tba/*` は実際は `:8440` (tbarouter) → `:8430` (tbaengine) を通る。フロントは router を意識しない。

### サービス指定

リクエスト body に `service: "novelforge" | "articleforge" | "budgetcode" | ...` を含めると、サービス別 prompt / context が適用される。

---

## NovelForge API（novelforge.takawasi-social.com）

| メソッド | パス | 用途 |
|---|---|---|
| GET | `/health` | ヘルス |
| GET | `/api/me` | ユーザ情報（CG 経由） |
| POST | `/api/goal-spec/start` | TBA 経由 goal_spec 対話開始 |
| POST | `/api/goal-spec/continue` | 続き |
| POST | `/api/generate/start` | Wave 生成開始 |
| POST | `/api/generate/accept-beat` | beat 承認 |
| POST | `/api/generate/regenerate` | 再生成 |
| GET | `/api/doc/{id}` | doc 取得 |
| POST | `/api/import` | text import |
| POST | `/api/goal-spec/series/create` | シリーズ作成 |
| GET | `/api/goal-spec/series/list` | シリーズ一覧 |
| GET | `/api/goal-spec/series/{id}/docs` | シリーズ配下 doc 一覧 |

データモデル:
```
Series { id, title, description, created_at }
NovelDocument { id, title, body, beats[], series_id?, created_at, updated_at }
Beat { id, type: "narrator|dialogue|action|scene_change", content, status }
```

---

## ArticleForge API（articleforge.takawasi-social.com）

| メソッド | パス | 用途 |
|---|---|---|
| GET | `/health` |  |
| GET | `/api/me` |  |
| POST | `/api/goal-spec/start` |  |
| POST | `/api/goal-spec/continue` |  |
| POST | `/api/generate/start` |  |
| POST | `/api/generate/accept-beat` |  |
| POST | `/api/generate/regenerate` |  |
| GET | `/api/doc/{id}` |  |
| POST | `/api/import` |  |
| POST | `/api/goal-spec/category/create` | カテゴリ作成 |
| GET | `/api/goal-spec/category/list` |  |
| GET | `/api/goal-spec/category/{id}/docs` |  |
| POST | `/api/goal-spec/tags/{doc_id}` | タグ更新 |
| GET | `/api/goal-spec/by-tag/{tag}` | タグ検索 |

beat_type: `intro | body | example | conclusion`（旧 narrator 系も互換維持）

---

## BudgetCode API（budgetcode.takawasi-social.com）

| メソッド | パス | 用途 | 認証 |
|---|---|---|---|
| GET | `/workspace.html` | workspace UI 配信 | （静的） |
| GET | `/api/me` | ユーザ情報 | Cookie |
| GET | `/api/projects/list` | プロジェクト一覧 | Cookie |
| GET | `/api/state` | 現在の作業状態 | Cookie |
| POST | `/api/run` | 実行（TBA SSE proxy） | Cookie |
| GET | `/api/logs?project=<id>` | ログ取得 | Cookie |
| GET | `/api/turns?project=<id>` | ターン履歴 | Cookie |
| GET | `/api/files?project=<id>` | ファイル一覧 | Cookie |
| POST | `/api/estimate` | 見積もり計算 | Cookie |
| POST | `/api/chat/history` | チャット履歴取得 | Cookie |
| POST | `/api/chat/reset` | チャットリセット | Cookie |
| POST | `/mcp` | MCP（`budgetcode_estimate` / `budgetcode_execute`） | Bearer |

`/api/projects/list` レスポンス:
```json
{
  "projects": [
    { "id": "proj-x", "name": "...", "runs": 12, "updated_at": "2026-04-27T..." }
  ],
  "base": "/path/on/vps"
}
```

`/api/estimate` レスポンス:
```json
{
  "phase1_cr": 5,
  "phase2_cr": 60,
  "phase3_cr": 5,
  "total_cr": 70,
  "modules_todo": 3,
  "usd_equivalent": 0.70
}
```

---

## LaunchPad API（launchpad.takawasi-social.com）

**方針**: 私的マイページ専用。**caller != owner で 403**。公開ショーケース化は禁止（違法コンテンツ責任を運営側で負えないため）。

| メソッド | パス | 用途 | 認証 |
|---|---|---|---|
| GET | `/mypage.html` | マイページ UI（テンプレ） | Cookie |
| GET | `/api/list` | 自分の artifact 一覧 | Cookie |
| GET | `/api/tree?service=<s>&run=<r>` | run 内ファイルツリー | Cookie |
| GET | `/api/read?path=<p>` | ファイル内容 | Cookie |
| GET | `/api/download?path=<p>` | DL（直接） | Cookie |
| GET | `/dl/<signed>` | signed URL DL（5分TTL） | URL signature |
| POST | `/api/launchpad/review` | TBA レビューに artifact を pass-through | Cookie |
| POST | `/mcp` | MCP（4ツール: list/tree/read/download） | Bearer |

### MCP OAuth（claude.ai connector 用）

| パス | 用途 |
|---|---|
| `/.well-known/oauth-authorization-server` |  |
| `/.well-known/oauth-protected-resource` |  |
| `/oauth/authorize` |  |
| `/oauth/token` |  |
| `/oauth/register` |  |

フロント（マイページ）は OAuth エンドポイントは触らない。

---

## MemForge API（memforge.takawasi-social.com）

SI Bridge と同バイナリ。SaaS インスタンスとして空 DB で起動。

| メソッド | パス | 用途 | 認証 |
|---|---|---|---|
| GET | `/` | ランディング（静的） | 不要 |
| POST | `/api/runner/layer` | layer write | Bearer/Cookie/APIkey |
| GET | `/api/runner/layer?path=<p>` | layer read | 同上 |
| POST | `/mcp` | MCP（card_write / recall 等 6+4 ツール） | 同上 |

フロント（ランディング）は MCP 接続情報を表示するのみ。書き込みは Claude.ai connector や API クライアントから。

### MCP 接続情報（フロント表示用）

- エンドポイント: `https://memforge.takawasi-social.com/mcp`
- 認証: API key（CreditGate developer page で発行）
- 製品キー: `key_memforge_8ebeb55c0b23ecff7cba4ae68eb252ca`（プロダクト識別、ユーザ毎の API キーとは別）

---

## Contact Form API（takawasi-social.com）

事業者様 無料相談フォームのみ使用。

| メソッド | パス | 用途 | 認証 |
|---|---|---|---|
| POST | `/api/contact` | 申込受信 → SI 中央メモリ収納 | 不要（origin 制限・rate limit） |
| GET | `/api/contact/health` | ヘルス | 不要 |

リクエスト body:
```json
{
  "company": "株式会社XX",
  "person": "氏名",
  "email": "...",
  "phone": "任意",
  "website": "任意",
  "service_type": "ai-agent | desktop-app | content | code | auth | mcp | other",
  "content": "相談内容自由記述",
  "consent_privacy": true,
  "hp_website": ""
}
```

成功レスポンス: `{ "ok": true, "id": "2026-04-28_xxxxxxxx" }`
失敗: 4xx + `{ "error": "..." }`（rate limit / honeypot / consent / email format / required missing）

CORS allowed: `https://takawasi-social.com` のみ。

---

## エラー HTTP コード規約

| コード | 意味 |
|---|---|
| 200 | 成功 |
| 201 | 作成成功 |
| 204 | 成功・本文なし |
| 302 | リダイレクト（OAuth 等） |
| 400 | バリデーションエラー |
| 401 | 未認証 → CG ログインへ誘導 |
| 402 | クレジット不足 → CreditGate /pricing へ誘導 |
| 403 | 権限不足（caller != owner 等） |
| 404 | 資源なし |
| 409 | 楽観ロック競合（SI bridge） |
| 429 | レート制限・quota |
| 5xx | サーバ側 |

レスポンス body は JSON で `{ "error": "メッセージ" }` を最低限含める。
