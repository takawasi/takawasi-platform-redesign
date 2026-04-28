# takawasi-platform フロントエンド全面ゼロベース再設計ブリーフ

生成: 2026-04-28 / 出典: `takawasi-platform/PLATFORM_FILE_MAP.md` v3.3 + `CB/.claude/rules/design-principles.md`

## このブリーフの目的

Claude Design に渡してフロントエンド一式をゼロから設計させるための入力 MD 集。デザインの自由は最大限。**ただしバックエンドが提供している契約と、各ページが必ず持たなければならない機能・要素は本ブリーフで詳細指定する。**

## 前提となる絶対制約（守らないと壊れる）

1. **i18n は言語別 HTML 力業**: `data-i18n` + JSON ロケール方式は禁止。`/ja/index.html` と `/en/index.html` を独立した自己完結ファイルとして用意する。`/index.html` は Accept-Language を見る JS リダイレクトのみ。
2. **Cookie 認証**: HttpOnly / Secure / SameSite。JWT 平文渡し禁止。CreditGate は `cg_session` cookie で全サブドメインに横断認証（domain=`.takawasi-social.com`）。
3. **HTTPS 強制**: 全サブドメイン Let's Encrypt 済。HTTP は HTTPS に 301 リダイレクト。
4. **モバイル必須**: 全ページがスマホ縦表示で破綻しないこと（M2 で改修済み: ログインボタンタッチターゲット 44px 以上、ハンバーガーメニュー、フォントサイズ可読）。
5. **特商法ページ常設**: 全フッターから到達可能（`/legal/tokushoho.html`）。
6. **ブランク原則**: 空白状態の画面は「入力後の自分の未来を想像させる場所」。完成形ビジュアルが先に見える設計にする。
7. **太らせてから削る**: 提示時点では全部載せでよい。「要らない」は takawasi が明言する。Claude Design 側で勝手に間引かない。

## フォルダ構造

```
takawasi-platform-redesign/
├── README.md                 ← 本ファイル（全体ブリーフ）
├── 00_デザインシステム.md      ← 横断: 色・フォント・コンポーネント・サイドバー・フッター・i18n方針
├── 01_バックエンドAPI契約.md   ← 横断: 全サービスのエンドポイント・認証・レスポンス契約
├── 宣伝ページ/                ← takawasi-social.com 配下の静的サイト群
│   ├── _index.md
│   ├── portal_landing.md       (takawasi-social.com / )
│   ├── promo_tba.md
│   ├── promo_novelforge.md
│   ├── promo_articleforge.md
│   ├── promo_budgetcode.md
│   ├── promo_memforge.md
│   ├── promo_takawasi_desktop.md
│   ├── promo_takawasi_novelforge_app.md
│   ├── promo_takawasi_articleforge_app.md
│   ├── promo_takawasi_budgetcode_app.md
│   ├── consultation.md          (事業者様 無料相談)
│   ├── docs_manual.md           (サービスマニュアル)
│   ├── legal_contact.md
│   ├── legal_privacy.md
│   ├── legal_terms.md
│   └── legal_tokushoho.md       (特商法)
└── 実ページ/                  ← 各サブドメインで動くアプリ UI
    ├── _index.md
    ├── creditgate.md            (cg.takawasi-social.com — login/pricing/purchase/history/earn/developer)
    ├── novelforge.md            (novelforge.takawasi-social.com — SPA)
    ├── articleforge.md          (articleforge.takawasi-social.com — SPA)
    ├── budgetcode_workspace.md  (budgetcode.takawasi-social.com — workspace)
    ├── launchpad_mypage.md      (launchpad.takawasi-social.com — マイページ)
    └── memforge.md              (memforge.takawasi-social.com — ランディング+接続情報)
```

## 対象外

- **HTML Editor / StructLink**: 凍結済み（メニューから削除、サービスは稼働継続）。再設計対象外。
- **TBA Engine / TBA Router / SI Bridge / Contact Form**: バックエンド/API のみで UI なし（バックエンドAPI契約.md にエンドポイントのみ記載）。
- **デスクトップアプリ本体**: 別 repo（`takawasi-{desktop,novelforge-app,articleforge-app,budgetcode-app}`）。本ブリーフでは「DL 促進バナー」「紹介プロモページ」のみ範囲。

## 命名規則とパス設計

- 言語別ルート: `/ja/...` `/en/...`。デフォルト `/en/`。
- プロモ: `/promo/{ja,en}/<service>.html`
- マニュアル: `/docs/{ja,en}/index.html`
- 相談: `/consultation/{ja,en}/index.html`
- リーガル: `/legal/<page>.html`（言語切替は本文中で）

## 進め方の推奨

1. `00_デザインシステム.md` でトークン・コンポーネント・サイドバー・フッターを先に確定
2. `01_バックエンドAPI契約.md` で「ページが何を呼ぶか」の正解辞書を共有
3. 宣伝ページから着手（静的のみ、リスク低い）
4. 実ページは認証・状態保持・SSE などの動的要素あり、宣伝着地後

## 受け渡し後の運用

Claude Design からの出力 HTML/CSS/JS は本ブリーフのフォルダ構造に対応する形で受け取り、`takawasi-platform/portal/` および `static/<service>/` 配下に配置する。配置後の VPS デプロイは別作業。
