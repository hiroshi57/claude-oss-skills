---
name: di-sns-vibevoice-guide
description: VibeVoice（microsoft/VibeVoice）は、Microsoftが公開する音声AIのオープンソース群（長尺の文字起こし・ストリーミング認識・多言語対応など）。配信や動画の文字起こしからSNS用の字幕・テキストを作る用途に使う。SNS運用・動画制作とシナジー。MIT。
---

# VibeVoice（microsoft/VibeVoice）

## 何のツールか
Microsoft が公開する音声AIのオープンソース群です。長時間音声を「誰が・いつ・何を」の構造で文字起こしするASR、ストリーミング認識、エッジ向け量子化、多言語対応などを含みます。

## 使いどころ（DIシナジー）
配信や動画の文字起こしから、SNS用の字幕・テキストを作る流れに使えます。SNS運用・動画制作向け。会議・配信の長尺文字起こしや、オンプレ／エッジでの音声認識。

## 導入（PowerShell）
GPUなどの推論環境とモデルの準備が必要です（導入の手軽さは5段階中2）。Transformers や Azure 経由で使う方法もあります。

## 基本の使い方
音声データを入力して文字起こし・認識を行います。詳細はリポジトリ参照。

## 注意点
GPU前提で導入難度は高め。

## ライセンス
MIT License。

## 出典
- GitHub: https://github.com/microsoft/VibeVoice
- 掲載: https://meikan.moveai.jp/tools/vibevoice/ （掲載★5.8万＝meikan集計値）
