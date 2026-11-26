---
name: di-design-comfyui-guide
description: ComfyUI（Comfy-Org/ComfyUI、画像・動画生成をノードでつなぐOSS）の導入と使い方を案内する。バナー素材・LP素材・SNS画像を手元のGPUで生成・量産したいという相談から、PowerShellでの導入手順・ワークフローの組み方・注意点を返す。次のように言われたら使う：「ComfyUIを入れたい」「ComfyUIの使い方を教えて」「バナー素材をローカルで生成したい」「画像生成のワークフローを組みたい」「画像生成AIを社内PCで動かしたい」。使わない：バナーの構成案づくり（ads:di-design-bannerdraft-generate）、DI-MCPのbanner_generateでの画像生成、LPのデザインと素材一式（web-lp:di-design-lpvisual-generate）。
---

# ComfyUI（Comfy-Org/ComfyUI）

## 何のツールか
ノードグラフで生成ワークフローを組み、JSONで保存・再利用できる制作エンジンです。多数のオープンモデルにネイティブ対応し、ローカルの一般向けGPUでも効率よく動くよう最適化されています。ローカルAPIで外部から呼び出すこともできます。

## デジタルアイデンティティでの使いどころ
- **バナー・クリエイティブ制作**：バナー構成案（`di-design-bannerdraft-generate`）に沿った画像素材やバリエーションを、同じワークフローで量産する。
- **LP制作**：文字のない素材写真や背景の生成・加工（`di-design-lpvisual-generate` の素材づくり）。
- **SNS運用・動画制作**：投稿用の画像や短い動画素材の生成。

## 一般的な使いどころ
画像生成・編集や動画生成の手順を固定化して量産したい、モデルやパラメータを細かく比較したい、制作パイプラインに組み込みたいとき。

## 導入（PowerShell）
```powershell
# 推奨：Comfy Desktop（https://www.comfy.org/download）または Windows Portable 版
# CLI 派
python -m pip install comfy-cli
comfy install
# 手動派（先にGPUに合ったPyTorchを入れる）
git clone https://github.com/Comfy-Org/ComfyUI.git
cd ComfyUI
python -m pip install -r requirements.txt
python main.py
```

## 基本の使い方
モデルを `models\checkpoints`、VAEを `models\vae` に置き、ブラウザのキャンバスでノードをつないで実行します。公式のワークフローテンプレートから始め、カスタムノードは ComfyUI-Manager で管理します。

## 注意点
GPU・PyTorchのバージョン要件がある（古いPyTorchは更新を推奨）。カスタムノードは第三者コードなので出所を確認する。モデルごとのライセンス（商用可否）も別途確認。本体は GPL-3.0。

## 出典
- GitHub: https://github.com/Comfy-Org/ComfyUI
- 掲載: https://meikan.moveai.jp/tools/ （掲載★14.9万＝meikan集計値）
