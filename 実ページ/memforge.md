# MemForge（memforge.takawasi-social.com）

## 概要

- AI に記憶を持たせる SaaS。書き込み/読み出しは MCP 経由で外部クライアント（Claude.ai connector / 独自）から行う
- フロント自体は **ランディング + 認証後の MCP 接続情報表示** がメイン。データ閲覧 UI はオプション
- 認証: 不要（ランディング） / 必要（接続情報表示時）

## 画面構成

### 状態 A: 未認証（landing）

要素:
- ヒーロー: 「AI に、記憶させる。」/「Give your AI a memory.」+ 「ログインして接続情報を取得」CTA
- 特徴 3 点（card 単位記憶 / FTS5 全文検索 / MCP 対応）
- 使い方ステップ（CG ログイン → API キー発行 → MCP 接続）
- 料金（クレジット制 + quota 説明）
- 事業者様 無料相談 CTA
- フッター（共通）

### 状態 B: 認証済（MCP 接続情報）

ランディングは同じだが、認証後はヒーロー直下に追加カード:

- **MCP エンドポイント**:
  - URL: `https://memforge.takawasi-social.com/mcp`
  - コピーボタン
- **API キー取得方法**:
  - 「CreditGate developer page で発行」リンク → cg /developer.html
- **Claude.ai connector 設定例**:
  - URL: `https://memforge.takawasi-social.com/mcp`
  - 認証: OAuth（claude.ai 側で OAuth フローが走る）
  - 製品キー（プロダクト識別）: `key_memforge_8ebeb55c0b23ecff7cba4ae68eb252ca`（参考）
- **テストコマンド**:
  - curl による initialize / tools/list 例
  - レスポンス確認方法
- **使用状況（任意）**:
  - 残高 / quota 残り
  - 直近 7 日の write/read 回数

### 共通要素

- ヘッダー: ロゴ + 残高（認証時） + マイページリンク + ログアウト
- 言語切替
- フッター（共通）

## バックエンド呼び出し

| 動作 | エンドポイント |
|---|---|
| 認証チェック | `GET https://cg.takawasi-social.com/api/me` |
| 残高 | CG `/api/credits/balance` |
| MCP 動作確認（任意 ping） | `POST https://memforge.takawasi-social.com/mcp` JSON-RPC `initialize` |

注: MCP は フロントから直接叩かない（CORS / 認証フロー上不向き）。基本は外部クライアント用案内に専念。

## エラー処理

- 401: 「ログインしてください」CTA
- MCP 接続テストがあるなら、失敗時に「サーバ側エラー」を表示

## モバイル

- 1 カラム
- コピーボタン（モバイルでも使いやすい大きさ）

## SEO

- /: `index, follow`、title「MemForge — AI に記憶を | takawasi-platform」

## 注意

- 「データを書き込み/読み出しする UI を実装するか」はオプション。ランディング + 接続情報で MVP 成立
- もし最低限の閲覧 UI を入れる場合: card 一覧（read-only） / 検索ボックス（FTS5 経由） / 削除（自分のもののみ）程度
- 「課金 quota」を超えると 429。フロントは具体的な月次/日次の上限を表示（CG または bridge から取得）
