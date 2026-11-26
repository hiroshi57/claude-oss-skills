---
name: di-design-remotion-guide
description: Remotion（remotion-dev/remotion、Reactのコードで動画を作るフレームワーク）の導入と使い方を案内する。テンプレート化した動画広告・SNS動画を文言や商品だけ差し替えて量産したいという相談から、導入・テンプレート化・一括書き出し・会社ライセンスの確認点を返す。次のように言われたら使う：「Remotionを使いたい」「動画広告をテンプレートから量産したい」「Reactで動画を作りたい」「サイズ違いの動画をまとめて書き出したい」「数字が動くグラフ動画を作りたい」。使わない：HyperFramesでのモーション動画作成（video:di-design-videomotion-generate）、テーマからの自動動画生成（di-design-moneyprinterturbo-guide）、動画の分析（video:di-design-video-analyze）。
---

# Remotion（remotion-dev/remotion）

## 何のツールか
動画をReactのコンポーネントとして書き、MP4などに書き出すフレームワークです。エージェントに作らせる、エディタで編集する、コードで量産する、の3通りで使えます。字幕・トランジション・効果音などの部品と、Node.js・Lambdaでの一括レンダリング、アプリに埋め込むPlayerがあります。

## デジタルアイデンティティでの使いどころ
- **動画広告**：1つのテンプレートから訴求・価格・商品画像を差し替え、媒体別のサイズでまとめて書き出す。
- **SNS運用**：定型のリール・ショート動画（ランキング、数字の推移など）を量産する。
- **レポート**：広告実績の数字を動かすグラフ動画にする。社内の `video:di-design-videomotion-generate`（HyperFrames）と用途に応じて使い分ける。

## 導入（PowerShell）
```powershell
# 前提：Node.js
npx create-video@latest
```

## 基本の使い方
作成したプロジェクトでプレビュー画面（Studio）を開き、コンポーネントに文字・画像・動きを書いて調整します。量産は、差し替える値を props にしたテンプレートを作り、Node.js のレンダリングAPIやCLIでパターンごとに書き出します。エージェント向けの Agent Skills も公式にあります。

## 注意点
独自ライセンス。個人・従業員3名以下の営利団体・非営利団体は無料だが、それ以外の企業は会社ライセンス（有償）が必要と定めている。デジタルアイデンティティは無料枠の対象外にあたるため、業務利用の前に会社ライセンスの契約要否を確認すること。

## 出典
- GitHub: https://github.com/remotion-dev/remotion
- 掲載: https://meikan.moveai.jp/tools/ （掲載★7.6万＝meikan集計値）
