# TBA Engine プロモ（/promo/{ja,en}/tba.html）

## 概要

- TBA = takawasi-platform 基幹エージェント。9 段パイプライン（DS 意図読み → DS メモリ指定 → DS WEB 判定 → MiMo Recall → DS 計画 → MiMo/DS Flash 実行 → 段ログ → カード化 → MiMo Store）
- ターゲット: AI を業務統合したい個人事業主・開発者・MCP 早期採用者
- キャッチ: 「AIに、計画から実行まで、全部やらせる」/「Plan and execute, end to end.」

## ページ構成

1. **ヘッダー**（共通）
2. **ヒーロー**: メインコピー + サブコピー +「無料で試す」CTA + 短い動画 or アニメGIF（プレースホルダ可）
3. **特徴 3〜4 点**:
   - ⚡ 9 段パイプラインで「考えてから書く」
   - 🧠 SI 中央メモリで会話を記憶（claude.ai connector 接続可）
   - 🌊 サブツール（Web 検索 / ファイル操作 / LaunchPad）を自律実行
   - 💰 DS V4 Flash 基準 ×2 = 42 cr/1M tokens、明朗会計
4. **使い方ステップ**（3 ステップ）:
   1. CreditGate にログイン（Google）
   2. 残高チャージ or 初回ボーナスで開始
   3. ブラウザ UI / デスクトップアプリ / Claude.ai connector のいずれかで使う
5. **接続方法**:
   - **ブラウザ**: novelforge / articleforge / budgetcode の各サブドメイン
   - **デスクトップアプリ**: Takawasi Desktop（DL）
   - **MCP**: `https://engine.takawasi-social.com/mcp` に Claude.ai connector で接続
6. **料金**: クレジット制説明 + 「料金詳細 →」 CG /pricing
7. **対象ユーザ**: 「こんな方に」3 例
8. **事業者様 無料相談 CTA バナー**
9. **フッター**（共通）

## バックエンド呼び出し

- ログイン誘導: `https://cg.takawasi-social.com/login.html?next=...`
- 料金照会（任意）: `GET https://cg.takawasi-social.com/api/credits/pricing`
- ヘルス（フッター下に表示するなら）: `GET https://engine.takawasi-social.com/health`

## SEO

- title: 「TBA Engine — AIに計画から実行まで全部任せる | takawasi-platform」
- description: 9段パイプライン基幹エージェント
- OGP 画像: パイプライン図 or ロゴ
- canonical / hreflang
