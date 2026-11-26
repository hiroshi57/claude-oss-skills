---
name: di-sns-last30days-guide
description: last30days（mvanhorn/last30days-skill、Reddit・X・YouTubeなどの直近30日の話題を反応で重み付けして要約するスキル）の導入と使い方を案内する。商材カテゴリやブランドのトレンド・評判を掴みたいという相談から、導入・媒体のキー設定・定点観測の方法・注意点を返す。次のように言われたら使う：「last30daysを入れたい」「直近の話題をSNS横断で調べたい」「ブランドの最近の評判を知りたい」「SNS企画の前にトレンドを集めたい」「競合が最近どう語られているか見たい」。使わない：LLMOの調査結果の分析（llmo-proposal:di-llmo-surveyresult-analyze）、個別媒体の投稿・字幕の読み取り（di-sns-agentreach-guide）、SNS投稿の企画（sns:sns-post-plan-create）。
---

# last30days（mvanhorn/last30days-skill）

## 何のツールか
テーマを渡すと、複数のSNS・コミュニティを並列に検索し、反応の大きい投稿を重視して直近30日の動きを要約するスキルです。Reddit・HN・GitHubはキー不要で、X・YouTube・TikTokなどは初回のウィザードで設定して使えるようにします。結果の保存・継続的なトレンド観測・JSON出力にも対応します。

## デジタルアイデンティティでの使いどころ
- **SNS運用**：月次の投稿企画の前に、商材カテゴリの直近の話題と反応の大きい切り口を集める。
- **LLMO**：AIが参照しやすいReddit・YouTubeなどで、クライアントや競合がどう語られているかの定点観測（`di-llmo-company-analyze` の補助）。
- **広告運用**：新しい訴求軸やクリエイティブの切り口の材料集め（`di-ads-creative-generate` の前段）。

## 導入（PowerShell）
```powershell
# Claude Code（推奨・自動更新）：Claude Code のチャットで実行
#   /plugin marketplace add mvanhorn/last30days-skill
#   /plugin install last30days
# そのほかのエージェント（Node.js が必要）
npx skills add mvanhorn/last30days-skill -g
# 前提：Python 3.12 以上。YouTube を使うなら yt-dlp も入れる
python -m pip install yt-dlp
```

## 基本の使い方
エージェントで `/last30days <テーマ>` と打つと、その場でブリーフが返ります。テーマを決めずに「今〇〇で何が伸びているか」と聞くと発見モードになります。継続観測は保存オプションを使い、結果は既定で `ドキュメント\Last30Days` に保存されます。

## 注意点
X・TikTok・Instagram などはAPIキーや外部サービス（ScrapeCreators は無料枠の後に従量課金）が要る。情報源は英語圏中心なので、日本の話題には弱い前提で使う。反応の大きさは事実の正しさを意味しないため、数字や主張はクライアント資料に載せる前に一次情報で確認する。Claude Desktop 向けの Windows 対応は保留中と README に記載。MIT。

## 出典
- GitHub: https://github.com/mvanhorn/last30days-skill
- 掲載: https://meikan.moveai.jp/tools/ （掲載★7.5万＝meikan集計値）
