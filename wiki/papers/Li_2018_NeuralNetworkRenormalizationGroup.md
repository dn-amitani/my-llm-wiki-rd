---
title: Neural Network Renormalization Group
tags: [paper, 統計物理, 繰り込み群, 正規化フロー, 生成モデル, モンテカルロ]
sources: [raw/202612/1802.02840v4.pdf]
date: 2026-12-27
authors: [Shuo-Hui Li, Lei Wang]
venue: Physical Review Letters
year: 2018
url: https://doi.org/10.1103/PhysRevLett.121.260601
status: 斜め読み
related: ["[[concepts/RSMI-NE_vs_NeuralRG]]", "[[papers/Gokmen_2021_SymmetriesPhaseDiagramsRSMINE]]"]
---

# Neural Network Renormalization Group（NeuralRG）

## 書誌情報
- **原題**: Neural Network Renormalization Group
- **著者**: Shuo-Hui Li, Lei Wang
- **所属**: 中国科学院物理研究所, 中国科学院大学, Songshan Lake Materials Laboratory
- **掲載**: *Physical Review Letters*, 121, 260601 (2018)。プレプリントは arXiv:1802.02840（v4, 2018-12-19, cond-mat.stat-mech）
- **URL/DOI**: https://doi.org/10.1103/PhysRevLett.121.260601 ／ arXiv: https://arxiv.org/abs/1802.02840
- **ローカルPDF**: `raw/202612/1802.02840v4.pdf`

## 一言でいうと
MERA 型の階層構造に正規化フロー（Real NVP の bijector：disentangler と decimator）を積み重ねた可逆生成モデルで、物理変数から相互情報量の小さい潜在変数への変換を「繰り込み群（RG）フロー」として学習する変分 RG 手法 **NeuralRG** を提案した。厳密で扱いやすい尤度を持ち、確率密度蒸留（自由エネルギーの変分上界）で学習でき、2D Ising 模型で互いに独立な集団変数の同定と、潜在空間でのハイブリッドモンテカルロによるサンプリング加速を示した。

関連: [[papers/Gokmen_2021_SymmetriesPhaseDiagramsRSMINE]]（比較: [[concepts/RSMI-NE_vs_NeuralRG]]）
