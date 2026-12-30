---
title: Compression theory for inhomogeneous systems
tags: [paper, 統計物理, 繰り込み群, 相互情報量, グラフ, 準結晶, 組合せ最適化]
sources: [raw/202612/papers/2301.11934v3.pdf]
date: 2026-12-17
authors: [Doruk Efe Gökmen, Sounak Biswas, Sebastian D. Huber, Zohar Ringel, Felix Flicker, Maciej Koch-Janusz]
venue: Nature Communications
year: 2024
url: https://doi.org/10.1038/s41467-024-54341-8
status: 読了
related: ["[[concepts/RSMI-NE]]", "[[entities/企画書_A2A群協調]]", "[[entities/年計_27年度_知識シス室]]"]
---

# Compression theory for inhomogeneous systems（非一様系の圧縮理論）


## 書誌情報
- **原題**: Compression theory for inhomogeneous systems
- **著者**: Doruk Efe Gökmen, Sounak Biswas, Sebastian D. Huber, Zohar Ringel, Felix Flicker, Maciej Koch-Janusz
- **所属**: ETH Zurich（理論物理研究所）, シカゴ大学（James Franck Institute／統計学科）, National Institute for Theory and Mathematics in Biology, ヴュルツブルク大学, ヘブライ大学, ブリストル大学, チューリッヒ大学, Haiqu, Inc.
- **掲載**: *Nature Communications*, 15, 10214 (2024)。プレプリントは arXiv:2301.11934（v3, 2024-11-26, cond-mat.stat-mech）
- **URL/DOI**: https://doi.org/10.1038/s41467-024-54341-8 ／ arXiv: https://arxiv.org/abs/2301.11934
- **ローカルPDF**: `raw/202612/papers/2301.11934v3.pdf`（本文＋補足情報 Supplementary Information）
- **コード**: https://github.com/RSMI-NE/RSMI-NE （Zenodo: 10.5281/zenodo.5676351、NetworkX バックエンドによるグラフ対応版）
- **データ**: Figshare https://doi.org/10.6084/m9.figshare.27245481

## 一言でいうと
繰り込み群（RG）を「グラフ上の情報の非可逆圧縮」として定式化し直すことで、並進対称性のない任意のグラフ上でも関連自由度（relevant DOF）をデータから自動抽出できることを示した。[[concepts/RSMI-NE|RSMI-NE]] を非一様グラフへ拡張し、Ammann-Beenker 準結晶上のダイマー模型で「離散スケール不変性（DSI）を持つ、共形対称性の破れた特異な臨界点」を発見、さらにランダムグラフ上の反強磁性体で最適二分割（Max-Cut）を見出した。

## 提案手法

### 格子からグラフへ:鍵となる一般化

今回の手法の土台は、研究チームの一部が以前に開発した、規則格子(並進対称な系)のための圧縮理論的なくりこみ群である。ポイントは、その中心にある変分原理(本文の式2、「ブロックの圧縮後の変数が、遠く離れた環境についてできるだけ多くの情報を持つように最適化せよ」という原理)に登場するブロックや環境が、実は規則格子の上でなくても定義できるという点にある。「近い」「遠い」が測れる空間でさえあればよい。

そこで研究チームは、グラフ上の「距離」として、ある点から別の点まで辺を何本たどれば着くかという**グラフ距離**を採用した。局所的な構造を持つグラフであれば、これは空間スケールの意味のある尺度になる。こうして、どんな幾何構造でも最適な粗視化を定義できるようになった。

この枠組みは、不規則系のくりこみ群が抱えるもう一つの難問も解決する。粗視化を一段進めるたびに、新しい変数がどうつながっているか、つまり「粗視化後のグラフ」の形が変わってしまうという問題だ。本手法では、粗視化後のグラフの構造を、新しく得られた集団的自由度どうしの**相関そのもの**で決める。これにより、空間のつながり方(トポロジー)と相互作用の両方が自然に考慮される。

### 系をどう切り分け、どう粗くするか

具体的には次のように進める。まず、グラフ $G$ の上に微視的な自由度が住んでいるとする。自由度は頂点の上にあっても、辺の上にあっても(ダイマー模型はこちら)、両方にあってもよい。系全体の配置を表すのは、高次元の確率変数 $\mathcal{X}$ で、確率分布 $P(\mathcal{X})$ に従う。

次に、グラフを局所的な小さな部分グラフ(パッチ)に分割する。

$$G = \bigcup_i V^i$$

これに対応して、配置も $\mathcal{X} = \bigcup_i \mathcal{V}^i$ と分割される。粗視化とは、これを新しい変数 $\mathcal{X}' = \bigcup_i \mathcal{H}^i$ へ写す条件付き確率分布として定義される。

$$P(\mathcal{X}'|\mathcal{X}) = \prod_i P_{\Lambda^i}(\mathcal{H}^i|\mathcal{V}^i) \tag{7}$$

> **式の読み方**
> 左辺は「微視的な配置 $\mathcal{X}$ が与えられたとき、粗視化後の配置 $\mathcal{X}'$ がどうなるか」を表す確率。右辺の $\prod$ は掛け算の記号で、全体の粗視化が、ブロック $i$ ごとの独立な粗視化の掛け合わせとして書けることを意味している。ここで独立なのは「変換のルール」であって、「配置」ではないことに注意！ この式が表しているのは条件付き確率、つまり「微視的な配置 $\mathcal{X}$ がすでに与えられたとき、新しい変数をどう決めるか」というルールです。つまり、ブロック $i$ の新しい変数 $\mathcal{H}^i$ は、自分のブロックの中身 $\mathcal{V}^i$ だけを見て決まり、隣のブロックの中身は参照しない、ということだけです。ブロック同士の配置 $\mathcal{V}^i$ と $\mathcal{V}^j$ そのものは、当然ながら強く相関しています。各ブロックの粗視化の仕方は、パラメータ $\Lambda^i$ で決まる。ブロックごとに $\Lambda^i$ が違ってよいことが、不均一な系を扱ううえでの肝でです。

この写像は構造上、必ず情報を減らす圧縮になっており、エントロピー(情報量)は $H(\mathcal{H}^i) \le H(\mathcal{V}^i)$ を満たす。

ここで、二つの似た記号の違いに注意したい。$V^i$ はグラフ上の**場所**(パッチそのもの)で、$\mathcal{V}^i$ はその場所に乗っている自由度の**配置**、つまりサンプルごとに変わる確率変数である。パッチ $V^i$ は、グラフ距離で定めた「球」でもよいし、ABタイリングのタイルのように問題の構造が教えてくれる形でもよい。

### グラフを「ベクトル」に変えるトリック

ニューラルネットワークでグラフを扱うのは一般に厄介だが、今回は巧い抜け道がある。グラフの形がサンプルごとに変わらない(静的である)ので、各自由度に固定の番号を振ってしまえるのだ。いったんグラフ構造を使ってブロックと環境を定義してしまえば、あとはつながり方を忘れて、自由度を単に一列に並べたベクトルとして扱えばよい。

$$\underbrace{\{\mathcal{V}^i_j\}}_{\text{自由度の集合}} \xrightarrow[\text{置換}]{\text{固定された}} \underbrace{[\mathcal{V}^i_j]}_{\text{自由度のベクトル}} \tag{8}$$

> **式の読み方**
> バラバラに散らばった自由度の「集合」を、あらかじめ決めた順番で並べ直して「ベクトル」にする、という操作を表している。順番が全サンプルで共通なので、ベクトルの何番目の成分がグラフ上のどこに対応するかは常に同じ。これで、画像や音声を扱うのと同じ標準的なニューラルネットワークがそのまま使える。

ただし、このトリックはグラフ自体が時間とともに変化する場合には使えない。その場合は頂点の並べ替えに対する不変性を尊重する、別の工夫が必要になる。

### 何を最大化するのか:実空間相互情報量

粗視化の良し悪しを測る物差しが、圧縮後の変数 $\mathcal{H}^i$ と、離れた環境 $\mathcal{E}^i$ のあいだの**実空間相互情報量(RSMI)**である。

$$I(\mathcal{H}^i : \mathcal{E}^i) = \mathbb{E}_{P(\mathcal{H}^i,\mathcal{E}^i)}\left[\log P(\mathcal{H}^i,\mathcal{E}^i) - \log P(\mathcal{H}^i)P(\mathcal{E}^i)\right]$$

> **式の読み方**
> $\mathbb{E}$ は「平均をとる」という意味。括弧の中は、「$\mathcal{H}$ と $\mathcal{E}$ が実際に一緒に現れる確率」と「両者が無関係だと仮定したときの確率」の比(の対数)である。もし両者が無関係なら二つの確率は等しく、相互情報量はゼロになる。逆に、$\mathcal{H}$ を知ると $\mathcal{E}$ について多くのことが分かるほど、この値は大きくなる。つまり相互情報量は、「片方を見ると、もう片方についてどれだけ推測できるか」をビット単位で測った量だ。

この量は、圧縮後の変数を通じて粗視化写像 $\Lambda^i$ に依存する($I(\mathcal{H}^i:\mathcal{E}^i) \equiv I_{\Lambda^i}(\mathcal{H}^i:\mathcal{E}^i)$)。だから、これを最大にする $\Lambda^i$ を探すことが、そのまま最適な粗視化を探すことになる。遠く離れた環境との相関を追いかけるので、生き残るのは大スケールで効く特徴だけだ。実際、この目的関数と、臨界格子系で最も「重要」(くりこみ群の用語で「relevant」)な演算子とのあいだに形式的なつながりがあることが、数値的にも解析的にも示されている。

圧縮の強さは、$\mathcal{H}^i$ に使えるビット数をあらかじめ決めておくことで制御する。これは情報理論でいう「情報ボトルネック問題」のレート制約を直接実装したものにあたる。そして、この圧縮はグラフの構造と、その上に住む模型の物理の両方を反映している。どちらの情報も、ブロックと環境の配置サンプル $(\mathcal{V}^i, \mathcal{E}^i)$ の統計に含まれているからだ。

### 相互情報量を「見分けゲーム」で測る

とはいえ、高次元の確率分布に対して相互情報量を直接計算するのはほぼ不可能だ。そこで使われるのが、微分可能な相互情報量の**下界**(必ずそれ以下になる、計算しやすい見積もり)である。下界を押し上げれば、本物の相互情報量も押し上げられる。

この下界は「ニューラル・クリティック」と呼ばれる深層ニューラルネットワーク $f(\mathcal{X},\mathcal{Y})$ でパラメータ化される。発想は、相互情報量の推定を**分類問題**に置き換えることにある。クリティックは、本物の同時分布 $P(\mathcal{X},\mathcal{Y})$ から取り出した「正しいペア」と、二つを別々に取り出して組み合わせた「でたらめなペア」($P(\mathcal{X})P(\mathcal{Y})$ からのサンプル)を見分けるよう訓練される。両者をうまく見分けられるほど、二つの変数のあいだには強い関係がある、というわけだ。

> **たとえるなら**
> 写真と、その写真に添えられたキャプションの組を想像してほしい。正しい組み合わせと、シャッフルした組み合わせを見分けられるなら、写真とキャプションのあいだには情報のつながりがある。見分けがつかないなら、両者は無関係に近い。

研究チームはこの技術を使い、規則格子上で式2の変分原理を実装した**RSMI-NE**アルゴリズムを以前に開発していた。そこではクリティック $f$ と粗視化写像 $\Lambda$ が、確率的勾配降下法で**同時に**最適化される。今回は、グラフが定める固定座標系に沿って配置をベクトル化することで、この枠組みを任意の静的グラフへ拡張した。グラフ版のコードはNetworkXをバックエンドとして公開されている。

### 粗視化写像とクリティックの中身

粗視化は、内積にもとづくシンプルな形で与えられる。

$$\mathcal{H}^i_k := \tau\left(\Lambda^i_{kj}\mathcal{V}^i_j\right) \tag{9}$$

> **式の読み方**
> 右辺の $\Lambda^i_{kj}\mathcal{V}^i_j$ では、物理でよく使う「添字が二度出てきたら足し合わせる」という約束(アインシュタインの縮約記法)が使われており、$j$ について和をとっている。つまり、ブロック内の各自由度 $\mathcal{V}_j$ に重み $\Lambda_{kj}$ を掛けて足し合わせる、ごく素直な重み付き和だ。$k$ は新しい変数の何番目のビットかを表す。その結果を $\tau$ (たとえば符号関数:正なら1、負なら0)に通して、ビットに変換する。本文の図に出てくる赤と青の模様は、まさにこの重み $\Lambda_{kj}$ を各辺の上に色で描いたものである。

ここで $j$ はブロック内の空間的な位置を表し、その番号付けはグラフの頂点に振った固定ラベルにもとづいている。ダイマー模型では各位置の自由度は単なる数(スカラー)だったが、自由度がベクトルの場合も、フィルタの添字を一つ増やして $\Lambda^i_{kjl}$ とすれば扱える。より一般には非線形なニューラルネットワークを使うこともでき、場合によってはそれが必要になる。公開コードはそうした一般的な写像にも対応している。

問題は、$\tau$ によるビット化が「0か1か」の不連続な操作であるため、そのままでは勾配が流れず学習できないことだ。そこで**Gumbel-softmax**という技法が使われた。ベルヌーイ分布(コイン投げの分布)を、なめらかな連続分布で近似し、学習が進むにつれて徐々に本物のビットに近づけていく(アニーリング)。これにより、離散的なサンプリングを通して誤差逆伝播ができ、しかも離散化によって一定の圧縮率が保証される。緩和の速さは指数関数的なスケジュールで $5\times10^{-3}$ とし、学習の終わりには変数が事実上完全なビットになるようにした。

クリティックには、分離型の構造が採用されている。

$$f(\mathcal{H},\mathcal{E}) = u(\mathcal{H})^{\mathrm{T}}v(\mathcal{E}) \tag{10}$$

> **式の読み方**
> $u$ と $v$ はそれぞれ別のニューラルネットワークで、$\mathcal{H}$ と $\mathcal{E}$ を一つずつベクトルに変換する。$^{\mathrm{T}}$ は転置を表し、全体として二つのベクトルの内積(どれだけ同じ方向を向いているか)をとっている。正しいペアなら内積が大きく、でたらめなペアなら小さくなるよう学習させる、という見分けゲームの「審判」の正体がこれだ。

$u$ と $v$ はどちらも2層のネットワークで、隠れ層の次元は16、出力の次元は8である。

### 訓練の詳細

学習には、学習率 $10^{-3}$ の確率的勾配降下法を用いた。データは、ABタイリングのグラフ上で「有向ループ・モンテカルロ法」によって生成した5万個のダイマー配置である。用いたグラフ全体は26177個の頂点を含む。データは1000個ずつのミニバッチに分けて与え、データ全体を120周(エポック)学習させた。

スケール $\delta^s$ で粗視化するブロックは、本文の図2aに色分けして示した、$\sigma^s$ だけインフレーションしたタイルの上に定義される。対応する環境は、ブロックの中心からのグラフ距離で定めた**ドーナツ状の殻**だ。$\delta^2$ のスケールでは内半径 $L_{E_{\mathrm{in}}}=9$、外半径 $L_{E_{\mathrm{out}}}=24$、$\delta^4$ のスケールでは $L_{E_{\mathrm{in}}}=40$、$L_{E_{\mathrm{out}}}=64$ とした。内側に空けた隙間が、ブロックと環境の近距離の雑多な相関を遮断する役割を果たしている。

### データとコードの公開

本研究で生成されたデータは、Figshareリポジトリ(https://doi.org/10.6084/m9.figshare.27245481)で公開されている。RSMI-NEのソフトウェアも、Zenodoおよび GitHub(https://github.com/RSMI-NE/RSMI-NE)でオープンソースとして入手できる。

## 関連論文
- 先行研究（初代RSMI）: Koch-Janusz & Ringel, "Mutual information, neural networks and the renormalization group," *Nature Physics* 14, 578 (2018)
- 先行研究（RSMI-NE）: Gökmen et al., "Statistical physics through the lens of real-space mutual information," *PRL* 127, 240603 (2021)
- 先行研究（RSMI-NE 詳細）: Gökmen et al., "Symmetries and phase diagrams with real-space mutual information neural estimation," *PRE* 104, 064106 (2021)
- 理論的基盤: Lenggenhager et al., "Optimal renormalization group transformation from information theory," *PRX* 10, 011037 (2020)
- 理論的基盤: Gordon et al., "Relevance in the renormalization group and in information theory," *PRL* 126, 240601 (2021)
- 理論的基盤（情報ボトルネック）: Tishby, Pereira & Bialek, "The information bottleneck method" (2001)
- 要素技術（MI推定）: Belghazi et al., "Mutual information neural estimation (MINE)," ICML 2018／Poole et al., "On variational bounds of mutual information," ICML 2019／van den Oord et al., "Representation learning with contrastive predictive coding (InfoNCE)," arXiv:1807.03748
- 要素技術（離散化）: Jang, Gu & Poole, "Categorical reparameterization with Gumbel-softmax," ICLR 2017
- 対象問題の先行研究: Lloyd et al., "Statistical mechanics of dimers on quasiperiodic Ammann-Beenker tilings," *PRB* 106 (2022)／Flicker et al., "Classical dimers on Penrose tilings," *PRX* 10 (2020)
- 並行研究（相補）: Biswas & Parameswaran, "Discrete scale invariant fixed point in a quasiperiodic classical dimer model," arXiv:2302.07879 (2023)
- 比較対象（Max-Cut）: Goemans & Williamson, *J. ACM* 42, 1115 (1995)
- 関連（非線形粗視化の必要例）: Oppenheim et al., "Machine learning the operator content of the critical self-dual Ising-Higgs gauge model," arXiv:2311.17994 (2023)

※ 上記の関連論文はいずれも Wiki 未登録のため書誌のみ記載。
