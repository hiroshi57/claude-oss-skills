---
name: di-design-moneyprinterturbo-guide
description: MoneyPrinterTurbo（harry0703/MoneyPrinterTurbo、テーマから台本・素材・字幕・BGM付きの短尺動画を作るOSS）の導入と使い方を案内する。ショート動画や動画広告の試作を作りたいという相談から、導入・APIキー設定・WebUIとCLIでの生成手順・注意点を返す。次のように言われたら使う：「MoneyPrinterTurboを使いたい」「テーマからショート動画を自動で作りたい」「動画広告のたたき台を量産したい」「リールの試作を手早く作りたい」「字幕とBGM付きの動画を自動で作りたい」。使わない：HTMLで組むモーション動画（video:di-design-videomotion-generate）、SNS投稿の企画とラフ（sns:sns-post-create）、動画の分析（video:di-design-video-analyze）。
---

# MoneyPrinterTurbo（harry0703/MoneyPrinterTurbo）

## 何のツールか
LLMで台本を作り、Pexels などのフリー素材や手持ちの画像・動画を集め、音声合成・字幕・BGMを付けて動画に仕上げるツールです。WebUI・API・CLI・AIエージェント経由の4つの使い方があり、Windows 用デスクトップ版も配布されています。

## デジタルアイデンティティでの使いどころ
- **SNS運用**：リール・ショート動画のたたき台を、テーマだけ入れて素早く複数本作る。
- **動画広告**：縦型・横型の動画広告の試作を作り、訴求の当たり外れを早く検証する。
- **動画制作**：本制作（`video:di-design-videomotion-generate` など）の前の構成確認用。

## 一般的な使いどころ
ショート動画の試作を大量に回したい、台本から完成動画までの手作業を減らしたいとき。

## 導入（PowerShell）
```powershell
# 簡単：Releases の Windows x64 ZIP を解凍し MoneyPrinterTurbo.exe を起動
# pip 版（Python 3.11 推奨。公式パッケージ名は mpt）
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install mpt
mpt webui
```

## 基本の使い方
WebUI の基本設定でLLM・素材・音声サービスのAPIキーを登録→動画のテーマを入力→比率や音声・字幕を選んで生成します。CLI は `mpt cli --help`（ソース版は `uv run python cli.py --video-subject "テーマ"`）。

## 注意点
PyPI の `MoneyPrinterTurbo` は第三者のパッケージなので、公式の `mpt` を使う。Windows ではパスに日本語・空白を含めない。ffmpeg が見つからない場合は config.toml で ffmpeg_path を指定。素材や生成物の利用規約・権利は各サービスで確認すること。MIT。

## 出典
- GitHub: https://github.com/harry0703/MoneyPrinterTurbo
- 掲載: https://meikan.moveai.jp/tools/ （掲載★14.6万＝meikan集計値）
