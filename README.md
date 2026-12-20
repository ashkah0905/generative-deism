# 創発理神論 ｜ Generative Deism

本リポジトリは、[創発理神論の公式サイト](https://ashkah0905.github.io/generative-deism/)の公開・管理を目的としています。

## 運用方針

- 共同編集や教義の改訂提案は募集していません。
- Issue や Pull Request への返信・対応を保証するものではありません。
- 第三者による独自の解釈や派生思想の成立を妨げるものではありませんが、それらは提唱者本人による発信とは区別されます。

GitHub アカウント [ashkah0905](https://github.com/ashkah0905) は提唱者の識別情報として掲載しています。問い合わせ窓口として設けるものではありません。

## 開発環境

Astro で静的 HTML を生成します。公開用ビルドと同じ Node.js 24 と npm を推奨します。Node.js 22.17.0 は間接依存 undici の要件（22.19.0 以上）を満たしません。

## ローカル確認

1. 初回は `npm ci` で依存を復元します。
2. `npm run dev` で開発サーバーを起動します。
3. 表示された URL の末尾が `/generative-deism/` になっていることを確認します。
4. 本番相当の確認には `npm run build` の後に `npm run preview` を実行します。

## 原稿と図版

- ルートの「創発理神論_教義_v0.2.0.md」が正本です。教義ページは全文と見出しを、トップは「基本理念」の三行を読み込みます。改版時は両ページの参照先と教義ページの説明文も確認してください。
- 紹介文は `src/text/introduction.md`、サイトの説明は `src/text/about.md` にあります。
- 渦巻銀河と星空は本サイト用に幾何図形で作成した装飾です。実測星図や外部図版は使っていません。

## 公開手順（承認後のみ）

GitHub の Settings → Pages で Source を GitHub Actions に設定し、既定ブランチの Actions → Publish Astro to Pages → Run workflow から手動実行します。push のみでは公開されません。

## 日本語書体

[Noto Serif JP](https://fonts.google.com/noto/specimen/Noto+Serif+JP) をサイト内から配信します。[Google Fonts の配布 CSS](https://fonts.googleapis.com/css2?family=Noto+Serif+JP:wght@400..600&display=swap)（v34）の URL を相対パスに変更し、文字範囲ごとの可変 WOFF2 を `src/fonts/` に収録しています。本文は 400、タイトルとナビゲーションは 500、章・条の見出しは 600 です。英語のタイトルとフッターは Georgia 優先です。

フォントの再配布時には、著作権表示を含む [SIL Open Font License 1.1](public/NotoSerifJP-OFL.txt) を同梱してください。
