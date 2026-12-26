---
title: Symmetries and phase diagrams with RSMI-NE
tags: [paper, 統計物理, 繰り込み群, 相互情報量, 機械学習]
sources: [raw/202612/Gokmen-2021_chipping.pdf]
date: 2026-12-27
authors: [Doruk Efe Gökmen, Zohar Ringel, Sebastian D. Huber, Maciej Koch-Janusz]
venue: Physical Review E
year: 2021
url: https://doi.org/10.1103/PhysRevE.104.064106
status: 斜め読み
related: ["[[concepts/RSMI-NE_vs_NeuralRG]]", "[[papers/Gokmen_2024_CompressionTheoryInhomogeneous]]", "[[papers/Li_2018_NeuralNetworkRenormalizationGroup]]"]
---

# Symmetries and phase diagrams with real-space mutual information neural estimation

## 書誌情報
- **原題**: Symmetries and phase diagrams with real-space mutual information neural estimation
- **著者**: Doruk Efe Gökmen, Zohar Ringel, Sebastian D. Huber, Maciej Koch-Janusz
- **所属**: ETH Zurich, ヘブライ大学, チューリッヒ大学, シカゴ大学
- **掲載**: *Physical Review E*, 104, 064106 (2021)。プレプリントは arXiv:2103.16887（v3, 2021-10-18, cond-mat.stat-mech）
- **URL/DOI**: https://doi.org/10.1103/PhysRevE.104.064106 ／ arXiv: https://arxiv.org/abs/2103.16887
- **ローカルPDF**: `raw/202612/Gokmen-2021_chipping.pdf`
- **コード**: https://github.com/RSMI-NE/RSMI-NE

## 一言でいうと
実空間相互情報量（RSMI）を最大化する粗視化を、InfoNCE 下界による MI 推定ネットワークと Gumbel-softmax で離散化した粗視化ネットワークの同時学習で求める教師なしアルゴリズム **RSMI-NE** を詳述した。2D Ising 模型・相互作用ダイマー模型で相図・秩序変数・相関の性質を抽出し、多数の独立最適化で得られる「粗視化フィルタのアンサンブル」から破れた対称性や創発 U(1) 対称性まで読み取れること、さらに非平衡の chipping/aggregation 模型の相転移も検出できることを示した。

関連: [[papers/Gokmen_2024_CompressionTheoryInhomogeneous]]（非一様グラフへの拡張）、[[papers/Li_2018_NeuralNetworkRenormalizationGroup]]（比較: [[concepts/RSMI-NE_vs_NeuralRG]]）
