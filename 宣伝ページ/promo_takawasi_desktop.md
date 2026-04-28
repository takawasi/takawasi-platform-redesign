# Takawasi Desktop プロモ（/promo/{ja,en}/takawasi-desktop.html）

## 概要

- 統合デスクトップアプリ（Electron）。4 panel: TBA SSE チャット / xterm.js + node-pty ターミナル / takawasi-cli 同梱 / LaunchPad 一覧 + DL
- CreditGate OAuth を内蔵 BrowserWindow で完結
- ターゲット: ヘビーユーザ、ブラウザを開きたくない開発者、ターミナル + AI を一画面で扱いたい層
- キャッチ: 「世界最強のラッパー」/「The Ultimate Wrapper.」

## ページ構成

1. ヘッダー
2. **ヒーロー**: コピー + 「DL」(主要 OS の直リン 4 ボタン)
3. **特徴 4 点**:
   - 4 panel 統合（チャット / ターミナル / CLI / マイページ）
   - takawasi-cli 同梱、別 install 不要
   - CreditGate OAuth 内蔵
   - LaunchPad 一覧 + DL がワンクリック
4. **DL ボタン群**（GitHub Releases 直リン）:
   - macOS arm64 (.dmg)
   - macOS x64 (.dmg)
   - Windows x64 (.exe)
   - Linux x64 (.AppImage)
5. **インストール手順**: macOS Gatekeeper 回避 / Windows SmartScreen 警告対応の説明
6. **動作環境**: OS バージョン、メモリ最小 2GB
7. **特化アプリとの違い**: Takawasi Desktop = 全部入り / NovelForge App = 小説特化 / etc.
8. **事業者様 無料相談 CTA**
9. フッター

## バックエンド呼び出し

- アプリ DL: `https://github.com/takawasi/takawasi-desktop/releases/latest`
- アプリ内認証: アプリが内蔵 BrowserWindow で `https://cg.takawasi-social.com/login.html` を開き OAuth 完了

## SEO

- title: 「Takawasi Desktop — 世界最強のラッパー | takawasi-platform」
