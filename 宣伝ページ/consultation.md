# 事業者様 無料相談（/consultation/{ja,en}/index.html）

## 概要

- 法人 / 個人事業主向け CTA ページ。**実フォーム送信あり**（→ Contact Form API → SI 中央メモリ収納）
- ルート `/consultation/index.html` は Accept-Language 振り分け
- ターゲット: AI 導入を検討している事業者
- キャッチ: 「格安で、質が高い。」/「Affordable, High Quality.」
- robots: `noindex`（公開検索結果に出さない、CTA リンクからのみ到達）

## ページ構成

1. **ヘッダー**（共通）
2. **ヒーロー**
   - メインコピー
   - サブコピー「業務に合わせた構成を一緒に設計します」
3. **6 サービスカード**（再周知）
   - LLM エージェント（TBA）
   - デスクトップアプリ（Takawasi Desktop）
   - コンテンツ生成（NovelForge / ArticleForge）
   - 予算特化コード生成（BudgetCode）
   - 認証 + 課金基盤（CreditGate）
   - MCP サーバ（MemForge）
4. **申請フォーム**（中心要素）
   - 必須: 会社名 / 担当者名 / メールアドレス / 種別 (`service_type`) / 相談内容 / プライバシー同意
   - 任意: 電話番号 / Web サイト
   - **honeypot**: `hp_website` 隠しフィールド必須
   - 送信ボタン: 「送信する」、押下中は「送信中…」
   - 成功時: 緑のステータスメッセージ「受け付けました」+ ID 表示
   - 失敗時: 赤のメッセージ（バリデーション内容）
5. **5 ステップフロー**（フォーム下）
   1. 申請いただく
   2. 内容を確認
   3. 構成案を提示
   4. 合意・調整
   5. 実装・運用
6. **連絡先補足**: X DM `@takawasi_heintz`
7. **フッター**（共通）

## バックエンド呼び出し

- フォーム送信: `POST https://takawasi-social.com/api/contact`（同一オリジン）
- リクエスト body:
  ```json
  {
    "company": "...",
    "person": "...",
    "email": "...",
    "phone": "（任意）",
    "website": "（任意）",
    "service_type": "ai-agent | desktop-app | content | code | auth | mcp | other",
    "content": "...",
    "consent_privacy": true,
    "hp_website": ""
  }
  ```
- レスポンス成功: `{ "ok": true, "id": "2026-04-28_xxxxxxxx" }`
- レスポンス失敗: 400 + `{ "error": "..." }`
- ヘルスチェック（任意 monitoring）: `GET /api/contact/health`

## バリデーション規約

クライアント側でも事前 validate（サーバ側でも実施されるが UX のため）:
- email: HTML5 `type="email"` + 簡易正規表現
- 必須 4 項目: 会社名 / 担当者名 / メアド / 種別 / 相談内容 + 同意チェック
- 同意未チェックは送信ボタン disabled
- 送信前に honeypot に文字を入れない（CSS で完全非表示にする）
- per-IP rate limit 5/min（429 が返る前提でメッセージ「短時間に複数回送信されています、少し時間をおいてください」）

## SEO

- title: 「事業者様 無料相談 | takawasi-platform」
- meta robots: `noindex, nofollow`
- canonical 指定なしでよい

## 注意

- 「自動返信メールが来る」とは書かない（現状未実装）
- 「数営業日以内に返信」とも書かない（運用フロー未確定 — 現状は CC が定期的に inbox を覗いて takawasi に提示する方式）
- 「お申し込み」より「ご相談」の表現（敷居を下げる）
- フォーム以外に「X DM `@takawasi_heintz`」も併記して逃げ道を作る
