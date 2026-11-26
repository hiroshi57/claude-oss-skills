---
name: di-ad-browseruse-guide
description: Browser Use（browser-use/browser-use、LLMが実際のブラウザを操作するOSS）の導入と使い方を案内する。媒体管理画面の設定確認・LPのフォーム送信テスト・競合LPの巡回調査を自動化したいという相談から、導入・モデルとブラウザの指定・安全な権限の渡し方・注意点を返す。次のように言われたら使う：「Browser Useを入れたい」「管理画面の確認をブラウザ操作で自動化したい」「LPのフォームが動くか自動でテストしたい」「APIのないサイトの操作をAIに任せたい」「競合LPを巡回して情報を集めたい」。使わない：入稿シートと管理画面の照合そのもの（meta-sheet-admin-compare）、LPの表示崩れの検査（web-lp:di-web-lplayout-check）、入稿・停止などの書き込み操作。
---

# Browser Use（browser-use/browser-use）

## 何のツールか
LLMがPythonのコードを書き、Chrome（CDP）上でクリック・入力・ページ読み取りを繰り返してタスクを完了させるエージェントです。Python ライブラリ・CLI・ホスティング型クラウドの3通りで使え、結果を型付きの構造化データで受け取ったり、ダウンロード・アップロード・機密情報の受け渡しを扱えます。

## デジタルアイデンティティでの使いどころ
- **広告運用**：APIで取りにくい媒体管理画面の設定値の確認、入稿シートと管理画面の突き合わせ（`meta-sheet-admin-compare` の前段の情報取得）。
- **LP制作・CRO**：公開LPのフォーム送信テストや、CVまでの導線の動作確認。
- **SEO・LLMO**：競合LPや検索結果ページの巡回、AIチャット画面での回答の取得など、ログインや画面操作が要る調査。

## 導入（PowerShell）
```powershell
# 前提：Python 3.11 以上
python -m pip install "browser-use==1.0.8"
# 既定はBrowser Use Cloud のモデルとブラウザ（APIキーが必要）
browser-use login
# 手元のChrome＋自社契約のLLMで動かす場合は、OpenAI / Anthropic などのキーを環境変数に設定
$env:ANTHROPIC_API_KEY = "sk-ant-..."
```

## 基本の使い方
最小構成は `Agent('タスク').run_sync()` です。手元のブラウザと任意のモデルを使う場合は `Agent(task, llm=ChatAnthropic(...), browser=Browser('chromium'))` のように指定します。結果を表にしたいときは `output_model_schema` で受け取る型を決め、パスワードなどは `sensitive_data` で渡してモデルに見せないようにします。

## 注意点
既定設定ではクラウドのモデルとブラウザを使い、従量課金になる（Webサーチ機能も課金対象）。クライアントの管理画面を操作させるときは、閲覧権限のアカウントを使い、入稿・停止などの書き込み操作はさせない。匿名の利用統計は `ANONYMIZED_TELEMETRY=false` で止められる。各サイトの利用規約を確認すること。MIT。

## 出典
- GitHub: https://github.com/browser-use/browser-use
- 掲載: https://meikan.moveai.jp/tools/ （掲載★12.2万＝meikan集計値）
