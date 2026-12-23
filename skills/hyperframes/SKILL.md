---
name: di-design-hyperframes-guide
description: HyperFrames（heygen-com/hyperframes）は、HTMLとCSSで組んだ画面をそのままMP4動画に書き出すエージェント向けフレームワーク。製品紹介やSNS向け短尺動画、同型動画の量産に使う。動画広告・SNS運用・バナー制作とシナジー。Apache-2.0。
---

# HyperFrames（heygen-com/hyperframes）

## 何のツールか
HTMLとCSSで組んだ画面を、そのままMP4動画に書き出すエージェント向けの動画フレームワークです。実写のカット編集中心の作業には向きません。

## 使いどころ（DIシナジー）
動画広告・SNS運用・バナー制作と相性がよいです。LPやバナーのデザインを流用して動画化しやすく、広告用の動画量産にも使えます。製品紹介・説明動画・同型動画の量産向け。

## 導入（PowerShell）
```powershell
npx skills add heygen-com/hyperframes
```
Node.js の実行環境が必要です。Claude Code や Codex などにスキルとして入れ、指示文で動画を作らせます。CLIでも使えます。

## 基本の使い方
コーディングエージェントに、作りたい動画の内容を指示します。HTML/CSSのデザインを下地に動画を生成します。

## 注意点
実写素材のカット編集には不向き。Node.js環境が前提。

## ライセンス
Apache-2.0。

## 出典
- GitHub: https://github.com/heygen-com/hyperframes
- 掲載: https://meikan.moveai.jp/tools/hyperframes/ （掲載★11.2万＝meikan集計値）
