---
name: di-sns-agentreach-guide
description: Agent Reach（Panniantong/Agent-Reach、YouTube字幕・Reddit・Xなどをエージェントに読ませる導入キット）の導入と使い方を案内する。SNS・UGC上の話題や競合の動画広告の中身を集めたいという相談から、導入・媒体の追加・調査用アカウントの使い方・注意点を返す。次のように言われたら使う：「Agent Reachを入れたい」「YouTubeの字幕をエージェントに読ませたい」「Redditでの評判を集めたい」「SNSの声を調べられるようにしたい」「競合の動画広告の内容をテキストで取りたい」。使わない：直近30日のトレンド要約（di-sns-last30days-guide）、動画そのものを見た分析（video:di-design-video-analyze）、SNS投稿の企画（sns:sns-post-plan-create）。
---

# Agent Reach（Panniantong/Agent-Reach）

## 何のツールか
媒体ごとに本命と予備の取得ツールを組み合わせて入れ、`agent-reach` コマンドで検索・読み取りできるようにするキットです。YouTube・GitHub・Webは導入直後から使え、Reddit・Xなどログインが要る媒体は任意で追加します。動作確認・更新・削除もエージェントへの一言で行えます。

## デジタルアイデンティティでの使いどころ
- **SNS運用**：投稿企画（`sns-post-plan-create`）の前に、Instagram・X・YouTube上の話題や反応を集める。
- **LLMO**：AIの回答が参照しやすいReddit・YouTubeなどUGCでの、自社・競合の語られ方を把握する。
- **広告クリエイティブ**：YouTube動画の字幕を取り、競合の動画広告や訴求の言い回しを分析する。

## 導入（PowerShell）
```powershell
# エージェント（Claude Code など）に次の一文を渡し、公式手順で導入させる
# 「Agent Reachを入れて：https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md」
# 導入後の確認
agent-reach channels
```

## 基本の使い方
`agent-reach channels` で使える媒体を確認し、`agent-reach read <URL>` でリンク先を読み、`agent-reach <媒体> search "キーワード"` で検索します。媒体の追加・ログインの切り替え・状態確認はエージェントに自然文で頼めます。

## 注意点
PyPIの同名パッケージ `agent-reach` は別物なので使わない（GitHubの手順だけを使う）。ログインが要る媒体はChromeの該当サイトのログイン情報を専用ブラウザに複製するため、業務の主アカウントではなく調査用の別アカウントを使う。X・Instagramは実験扱いで、規制が厳しく突然使えなくなることがある。読み取り専用。中国系の媒体が中心の設計。MIT。

## 出典
- GitHub: https://github.com/Panniantong/Agent-Reach
- 掲載: https://meikan.moveai.jp/tools/ （掲載★11.5万＝meikan集計値）
