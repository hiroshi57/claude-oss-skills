---
name: di-seo-scrapling-guide
description: Scrapling（D4Vinci/Scrapling、構造変化に追従するPython製スクレイピングOSS）の導入と使い方を案内する。競合サイトのタイトル・見出し・本文や価格・キャンペーン情報を規約に沿って取得したいという相談から、導入・取得と抽出・巡回・robots.txtの順守・注意点を返す。次のように言われたら使う：「Scraplingを使いたい」「競合サイトの見出しを一括で取りたい」「競合の価格を定点観測したい」「ページ本文をMarkdownで集めたい」「サイトマップから全ページを取得したい」。使わない：55項目のSEO診断（seo:di-seo-siteaudit-analyze）、Search Consoleの分析（seo:di-seo-searchperf-analyze）、ログインや画面操作が要る取得（di-ad-browseruse-guide）。
---

# Scrapling（D4Vinci/Scrapling）

## 何のツールか
単発のHTTP取得から、ブラウザを使う動的ページの取得、中断と再開ができる大規模クロールまでを扱う枠組みです。要素の位置が変わっても追従するパーサ、robots.txt に従う設定、クリーンなMarkdown出力、AIエージェント向けのMCPサーバーとCLIを備えます。

## デジタルアイデンティティでの使いどころ
- **SEO**：競合サイトのタイトル・見出し・内部リンク・サイトマップの収集（`di-seo-siteaudit-analyze` の比較材料）。
- **広告運用・アフィリエイト**：競合の価格・キャンペーン・商品情報の定点観測。
- **LLMO**：自社・競合ページの本文をMarkdown化し、AIに引用されやすい情報が載っているかを点検する。

## 導入（PowerShell）
```powershell
# 前提：Python 3.10 以上
python -m pip install "scrapling[fetchers]"
scrapling install          # ブラウザを使う取得をするときだけ必要
# CLIだけ使う場合
python -m pip install "scrapling[shell]"
```

## 基本の使い方
Pythonでは `Fetcher.get(URL)` で取得し、`page.css('セレクタ::text').getall()` で値を抜き出します。CLIなら `scrapling extract get <URL> out.md` でページをMarkdownに保存できます。複数ページは Spider（`SitemapSpider` など）で巡回し、`robots_txt_obey` を有効にします。

## 注意点
READMEは教育・研究目的と明記し、各国のスクレイピング・プライバシー法令の順守は利用者の責任としている。ボット対策を回避する機能があるが、クライアント業務では対象サイトの利用規約とrobots.txtを守り、回避機能は使わない。アクセス間隔を空け、取得データの扱いも社内ルールに従う。BSD-3-Clause。

## 出典
- GitHub: https://github.com/D4Vinci/Scrapling
- 掲載: https://meikan.moveai.jp/tools/ （掲載★10.6万＝meikan集計値）
