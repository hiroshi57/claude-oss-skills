---
name: di-design-opendesign-guide
description: OpenDesign（nexu-io/open-design、デザインシステムに沿った試作をエージェントと作るOSS）の導入と使い方を案内する。クライアントのDESIGN.mdに沿ってLPのたたき台・バナー案・提案ビジュアルを作りたいという相談から、導入・Claude Codeとの連携・注意点を返す。次のように言われたら使う：「OpenDesignを使いたい」「ブランドに沿ったLPの試作を出したい」「DESIGN.mdからデザイン案を作りたい」「バナー案を複数パターン出したい」「デザインシステム準拠のプロトタイプを作りたい」。使わない：LP制作の通し（web-lp:di-web-lpproduction-generate）、LPのデザインと素材の確定（web-lp:di-design-lpvisual-generate）、デザインの採点（web-design:di-design-webpage-check）。
---

# OpenDesign（nexu-io/open-design）

## 何のツールか
ブランドの約束事を書いた `DESIGN.md` を読み、Webページ・資料・ダッシュボード・画像・動画（HyperFrames）を作るデザインエージェントのワークスペースです。デスクトップアプリ（macOS / Windows）で使うほか、Claude Code などにMCPとして組み込めます。150以上のデザインシステムとスキル・テンプレートを同梱しています。

## デジタルアイデンティティでの使いどころ
- **LP制作**：構成案（`di-web-lpoutline-generate`）の後、クライアントのブランドに沿ったLPの試作を複数パターン出す。
- **バナー・クリエイティブ制作**：同じデザインシステムからバナー案や画像素材を作る。
- **提案**：提案書のビジュアル案やダッシュボードのモックを作る。

## 導入（PowerShell）
```powershell
# 推奨：Windows (x64) 版デスクトップアプリを入れる
#   https://open-design.ai または https://github.com/nexu-io/open-design/releases
# Claude Code から使う場合（od コマンドが入った後）
od mcp install claude
```

## 基本の使い方
アプリでブリーフを入力し、使うデザインシステム（クライアントの `DESIGN.md`）を選んでプロトタイプを生成→チームでコメントしながら修正します。既存のリポジトリと `DESIGN.md` を渡して、実コンポーネントをブランド仕様に合わせて直させることもできます。

## 注意点
モデルは自分のAPIキーやエージェントの契約を使う（BYOK）ため、その利用料がかかる。クラウド版は有料。同梱デザインシステムには実在ブランドの模倣が含まれ得るので、クライアント案件では必ず先方の素材とガイドラインを使う。生成物の権利と表現（薬機法など）は社内ルールで確認する。Apache-2.0。

## 出典
- GitHub: https://github.com/nexu-io/open-design
- 掲載: https://meikan.moveai.jp/tools/ （掲載★10.9万＝meikan集計値）
