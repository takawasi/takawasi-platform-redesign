# NovelForge プロモ（/promo/{ja,en}/novelforge.html）

## 概要

- 小説執筆エージェント。シリーズ階層 + Wave 一括生成 + beat 編集
- ターゲット: Web 小説書き手、シリーズ作家、AI 共著したい層
- キャッチ: 「小説を書く。エージェントと一緒に。」/「Write novels. With your AI agent.」

## ページ構成

1. ヘッダー（共通）
2. **ヒーロー**: コピー + 「無料で試す」+ サブ「特化アプリ DL」
3. **特徴バッジ 3 点**:
   - ⚡ 執筆速度 10倍
   - 🧠 設定を記憶（シリーズ階層）
   - 🌊 Wave 一括生成
4. **デモ**: スクリーンショット or GIF（goal_spec 対話 → Wave 生成 → beat 編集の流れ）
5. **使い方 3 ステップ**:
   1. 小説の方向性を AI と対話（goal_spec）
   2. Wave で一括生成
   3. beat 単位で承認・再生成
6. **シリーズ機能**: 親シリーズ + 子作品の階層、世界観共有、設定の継承
7. **2 つの使い方**: ブラウザ版（novelforge.takawasi-social.com） / 特化アプリ（DL）
8. **料金**: TBA 経由のため LLM 課金 = 42 cr/1M tokens
9. **事業者様 無料相談 CTA**（コンテンツ大量生産の相談先として）
10. フッター

## バックエンド呼び出し

- ログイン誘導: `https://cg.takawasi-social.com/login.html?next=https://novelforge.takawasi-social.com/`
- アプリ DL: GitHub Releases `https://github.com/takawasi/takawasi-novelforge-app/releases/latest`

## SEO

- title: 「NovelForge — 小説エージェント | takawasi-platform」
- canonical / hreflang
