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

![FIG.1 非一様系での集団自由度の構成の模式図](../assets/Gokmen2024_fig1_09f5eda5.png)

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

## 課題設定
- データ量の増大で複雑系の探索は進んだが、生データを「適切な集団変数による簡潔な理論」へ蒸留することが鍵となる。統計物理では RG がその体系的手段だった。
- しかし生体組織の力学や金属ガラスなど、多くの複雑系は**非一様（inhomogeneous）**で、並進対称性を欠く不規則グラフ上の統計力学問題として表される。
- 並進対称系では「波長」を代理指標にして低エネルギー（関連）演算子をたどれたが、非一様系にはそのような明確な代理指標がない。そのため粗視化を局所ごとに注意深く設計する必要があり、実空間 RG は粗視化の選び方次第で不良定義にもなりうる。
- 加えて、乱れた系の RG では「スケールごとに粗視化後のグラフ構造が変わる」問題も扱わねばならない。
- → 事前の直観が乏しい非一様系で、①関連自由度の同定と②有効理論の導出を、幾何に依存しない形で行う方法が必要。

## 提案手法
### 圧縮理論としての RG（変分原理）
- 系をグラフ $\mathcal{G}$ 上の自由度（頂点・辺のいずれか、または両方）とし、局所部分グラフ（パッチ）$\mathcal{V}^i$ 上の配位 $\mathcal{V}_i$ を新しい有効自由度 $\mathcal{H}_i$ へ写す粗視化を、線形NN $\Lambda^i$ と非線形離散化写像 $\tau$ で表す：
  $$\mathcal{H}_i = \tau(\Lambda^i \cdot \mathcal{V}_i)$$
- 粗視化は**局所ごとに**、ブロックから距離を隔てた環境 $\mathcal{E}_i$ との相互情報量を最大化するよう最適化する：
  $$\Lambda^i := \arg\max I(\mathcal{H}_i : \mathcal{E}_i), \quad I(X:Y)=H(X)+H(Y)-H(X,Y)$$
- 環境 $\mathcal{E}_i$ は**グラフ距離**で定義する互いに素な部分グラフで、ブロックとの間の隔たり（バッファ）が無関係な短距離相関を遮蔽する役割を持つ。
- $\mathcal{H}_i$ を離散化（ビット数を固定）することで情報ボトルネック（rate 制約）が課され、$I(\mathcal{H}_i:\mathcal{E}_i) < H(\mathcal{V}_i)$ の**非可逆圧縮**となる。ボトルネックを通過した最も関連性の高い集団的特徴だけが $\mathcal{H}_i$ に残る。
- 粗視化は「グラフのトポロジー」と「その上の相互作用」の両方を、サンプル $(\mathcal{V}_i,\mathcal{E}_i)$ の統計を通じて反映する。局所最適化のため、領域ごとに異なる性質や、**場所によって異なる圧縮変数の濃度（ビット数）**も表現できる（FIG.1）。
- RG の関連性と圧縮理論の対応 [Gordon et al., PRL 2021] により、波長（純エントロピー系ではエネルギーすら）という代理指標なしに低スケーリング次元の演算子へ直接アクセスできる。
- 粗視化後のグラフ（スーパーグラフ）の接続は、新しい集団変数どうしの**相関**から決める。これにより「スケールごとに変わるグラフ構造」の問題にも対処する。
- 形式的には粗視化を $P(\mathcal{X}'|\mathcal{X})=\prod_i P_{\Lambda^i}(\mathcal{H}_i|\mathcal{V}_i)$ と定義し、エントロピーは単調に減少する（$H(\mathcal{H}_i)\le H(\mathcal{V}_i)$）。

### 実装（RSMI-NE のグラフ拡張）
- **静的グラフのトリック**: グラフ構造が固定なら、全サンプルで共通の頂点インデックスを定義できる。$\mathcal{V}_i,\mathcal{E}_i$ をグラフで切り出した後は、固定の置換でベクトル化して標準的なNNで扱える（動的グラフでは頂点の置換不変性を尊重する必要があるため、このトリックは使えない）。
- **相互情報量の推定**: 微分可能な MI 下界（MINE, InfoNCE 等）を用い、同時分布からの正例ペアと周辺分布の積からの負例ペアを識別する**対照学習**の分類問題に帰着させる。ニューラル critic は分離型 $f(\mathcal{H},\mathcal{E})=u(\mathcal{H})^\top v(\mathcal{E})$（$u,v$ は2層NN、隠れ次元16、出力次元8）。
- **粗視化 ansatz**: 内積型 $\mathcal{H}^i_k := \tau(\Lambda^i_{kj}\mathcal{V}^i_j)$（$\tau$ は符号関数などの二値化）。ベクトル自由度にはフィルタのランクを1つ上げて対応。非線形な深層NNによる写像もコードはサポート。
- **離散化**: Gumbel-softmax トリック（ベルヌーイ分布のアニーリング緩和）で離散サンプリングを通して誤差逆伝播。アニーリングの指数緩和率 $5\times10^{-3}$ で、学習終了時には実質的に二値になる。
- **符号長の決定**: $\Lambda$ の成分数（ビット数）を1つずつ増やして学習し、MI が**飽和**した点を最適な符号長とする（長さは与えない）。

## 実験・結果
### 1. Ammann-Beenker（AB）準結晶上のダイマー模型
![FIG.2 AB タイリングの自己相似性と粗視化ブロック](../assets/Gokmen2024_fig2_3c4ddccd.png)

- **対象**: AB タイリングは菱形と正方形の2種のタイルで平面を準周期的に埋め、結晶学的に「禁制」の8回対称な回折像を持つ。インフレーション写像 $\sigma$ と白銀比 $\delta=1+\sqrt{2}$ による辺長の再スケールで再帰的に生成でき、離散的な再スケールに対して不変。ダイマー模型は辺上の自由度で、各頂点でちょうど1本の辺だけがダイマーで占有される硬い局所制約を持つ。
- **背景となる予想**: AB タイリング（Penrose タイリングと異なり完全マッチングを持つ）上のダイマー相関は複雑な空間構造を伴う準べき乗則減衰を示し、完全マッチングの組合せ論的証明は異なるスケールの自己相似な有効マッチング問題の階層を示唆していた。ここから「タイリングだけでなくダイマー物理自体も DSI を示す」という予想があったが、証明も微視的機構も未解明で、$D\ge2$ の準周期系の一般的 RG 手法は未成熟だった。
- **データ・設定**: 有向ループ・モンテカルロで生成した 50,000 サンプル、全グラフ 26,177 ノード。学習率 $10^{-3}$、ミニバッチ 1000、120 エポック。ブロック $\mathcal{V}$ は $\sigma^s$ でインフレートしたタイル（スーパー頂点の連結数 $n=8,3,4,5$ の4クラス）。環境 $\mathcal{E}$ はグラフ距離による殻で、$\delta^2$ では内径 9／外径 24、$\delta^4$ では内径 40／外径 64。

![FIG.3 集団的クロック変数の発見](../assets/Gokmen2024_fig3_3f7c681d.png)

- **集団自由度 = $\mathbb{Z}_n$ クロック変数**:
  - 最適ビット数は MI の飽和点から、8-スーパー頂点で4ビット、3-スーパー頂点で2ビットと**クラスごとに異なる**値が得られた。非線形な $\Lambda$ にしても保存情報量は増えず、線形で十分。
  - クラス8では16通りの4ビット符号のうち**8つだけ**が使われ、すべて等確率 1/8。それでも3ビット（ちょうど8符号）では最適にならない。8状態は各符号がハミング距離1の隣接を2つ持つ**閉じた8サイクル**（例 `1101→1100→…→1001→1101`）を成し、符号理論の4次元 "coil-in-the-box" 問題の解になっている。
  - 学習されたフィルタは局所対称性の表現を担う。$\pi/4$ 回転で $(\Lambda^8_1,\Lambda^8_2,\Lambda^8_3,\Lambda^8_4)\to(\Lambda^8_4,-\Lambda^8_3,-\Lambda^8_1,-\Lambda^8_2)$（巡回群 $C_8$ の生成元の表現）。これを符号に作用させると上記8サイクルがちょうど生成され、8状態がスーパー頂点の8本の辺方向に対応づく → $\mathcal{H}^8$ は $\mathbb{Z}_8$ クロック変数。
  - クラス3では3つの2ビット符号を使い、2つが等確率で残り1つが確率 1/8。鏡映で $(\Lambda^3_1,\Lambda^3_2)\to(\Lambda^3_2,\Lambda^3_1)$ と入れ替わり、入れ替え不変な `11` が8-頂点向きの辺、`01`/`10` が残り2辺に対応 → 3状態クロック変数。
  - この結果は $\sigma^{-2}$ と $\sigma^{-4}$ の両スケールで成り立つ（DSI の最初の兆候）。正方格子ダイマーでは創発的連続 U(1) 対称性が現れるのと対照的に、ここでは**粗視化後も自由度が離散のまま**。

![FIG.4 創発的ダイマー排他則とスケールを跨ぐ自己相似な相関](../assets/Gokmen2024_fig4_d21fb281.png)

- **クロック変数の束縛による創発的スーパーダイマー**:
  - 1つの頂点の状態で条件付けた分布 $P(\mathcal{H}^8|\mathcal{H}^3)$ は鋭く局在する。3-頂点が8-頂点を向けば8-頂点も対応方向を向き、他の方向は排除される。
  - 全相関を調べると、有効自由度は隣接のうち**ちょうど1つ**とペアになり、スーパー準格子の辺上に**スーパーダイマー**を形成する（ハードダイマー制約に従う）。さらに局所制約だけでなく長距離のダイマー間相関も微視的ダイマーを高精度に再現する。
  - これが $\delta^{-2}$、$\delta^{-4}$ の両スケールで成立（$\delta^{-4}$ ではロックがさらに鋭い）し、**3スケールにわたる DSI** を実証した。$\sigma^{-4}$ の粗視化フィルタは 2,760 本の微視的リンクを含み、約 $2^{10^3}$ のダイマー微視状態の対称性と大域相関を、人間の直観では推測・解析がほぼ不可能な構造化された線形写像に符号化している。
- **考察**: 連続スケール不変性（共形対称性の一側面）は臨界現象の標準的な特徴だが、ここでは共形対称性が離散部分群へ破れた特異な臨界現象が現れ、大域的な連続体有効理論による記述を難しくする。「準結晶性は常に RG irrelevant である」という通説 [Luck 1993] に挑戦する結果でもある。
- **奇数次スケール（補足 I）**: DSI を示すのは偶数次デフレーション $\sigma^{-2k}$ のみ。$\sigma^{-1},\sigma^{-3}$ では3-スーパー頂点での最大 MI が偶数次のほぼ半分に低下し、明確な3状態クロック変数も得られない。計算量的には $\sigma^{-4}$ の方が $\sigma^{-3}$ より難しいため、最適化失敗ではないと著者は述べている（誤差棒は5回の独立実行の標準偏差）。
- **ブロック形状への頑健性（補足 III）**: AB タイルではなくグラフ距離でブロックを定義しても、連結数と同数状態のクロック変数と創発的ダイマー排他が得られた。

### 2. 非二部ランダムグラフ上のフラストレート反強磁性イジング模型（補足 IV）
- **模型**: $E[s]=-J\sum_{(i,j)}s_is_j$（$J<0$）。基底状態探索は**Max-Cut 問題**と等価（一般グラフで NP 完全、APX 困難）。二部グラフなら自明な2彩色に帰着。
- **グラフ集団**: ランダム点集合の三角形分割に三角形中心ノードを加えて「植え込み二部構造」を持つ平面グラフを作り、菱形面の割合 $f$ で対辺を削除・交差させてフラストレーションを導入（ノード次数統計は不変、非平面化）。植え込み分割モデル（planted partition）に近い設定。
- **設定**: Wolff クラスタ・モンテカルロで配位を生成。$L_\mathcal{V}=5$, $L_\mathcal{B}=8$, $L_{\mathcal{E}_{out}}-L_{\mathcal{E}_{in}}=8$。MI は1ビットで飽和。

![補足 FIG.7 ランダムグラフ上の反強磁性秩序変数の構成](../assets/Gokmen2024_suppfig7_a62616ed.png)

- **結果**:
  - $f\le7.5\%$ で最適フィルタは植え込まれた正しい二分割を同定し、$\mathcal{H}=\mathrm{sgn}(\Lambda\cdot\mathcal{V})$ が反強磁性の局所秩序変数となる（$\Lambda\cdot\mathcal{V}$ の分布が $\beta$ とともに単峰→双峰へ＝自発的対称性の破れ）。
  - MI は符号反転 $\mathcal{H}\mapsto-\mathcal{H}$ に不変なので、少し重なる領域でフィルタの符号を合わせる**「ステッチング」**でゲージを固定し、局所粗視化を結合した大域秩序変数 $O_\Lambda=\langle|\sum_i \mathcal{H}_i|\rangle$ を構成。
  - $f\le7.5\%$ では低温で完全に「磁化」し、フラストレーションの効果は臨界温度を下げるだけ → **小さなフラストレーションは大域物理にとって irrelevant** と結論。相関関数は $\beta>0.5$ で長距離秩序を示す。

![補足 FIG.8 Max-Cut ベンチマーク](../assets/Gokmen2024_suppfig8_4dad174d.png)

- **Max-Cut ベンチマーク**（1084 ノード、$0<f<7.5\%$）:
  - RSMI のカット率は貪欲な局所 one-exchange 法（この領域では大域最適に到達）に近く、ランダム分割（0.5/辺）を大きく上回る。
  - 近似比 $\alpha=E/E_0$ は Goemans-Williamson（GW）アルゴリズムの最悪保証 $\alpha\ge0.87$ を上回る（$\alpha\approx0.95$）。ただし $f$ の増加とともに性能は低下し、最終的に GW 保証を下回る。
  - 実行時間は反復局所探索より大幅に短い。RSMI-NE の計算時間は主に MI を推定する critic が支配し、$(\mathcal{V},\mathcal{E})$ のサイズはほぼ一定なのでノード数に直接はスケールしない。主なスケーリング要因は「1ビット到達までの学習反復回数」（約500ノード付近で必要エポック数が増え実行時間が跳ね上がる）。MC 生成（10k サンプル）は一定の 2.36 秒のオフセット。
  - RSMI-NE は Max-Cut を解くようにハードコードされていないのに、二分割を最も関連する問いとして自ら特定した。逆に、既存の二分割アルゴリズム（GW や one-exchange）の結果を**計算的秩序変数**として使えば、粗視化なしでも長距離秩序を検出できることも示した（$f=5\%$ で $\beta\approx0.45$ 付近に相転移）。

## 限界・前提条件
### 論文が認める限界
- **静的グラフ前提**: 固定インデックスによるベクトル化は静的グラフでのみ可能。動的グラフでは頂点の置換不変性の扱いが必要。
- **DSI は偶数次スケールのみ**: 奇数次デフレーションでは DSI 的な記述が得られない。
- **フラストレーション増大時の性能低下**: $f$ が大きくなると Max-Cut 性能が低下し GW 保証を下回る。反強磁性が崩れる質的変化が起き、圧縮写像が新しい遅い観測量を追い始めてAFM秩序と混ざる可能性があるが、拡張相図の解明は今後の課題とされる。
- 臨界性の数値的な詳細研究や、スーパーダイマーの微視的解釈（参照配位に対する交互ダイマー経路）は並行研究 [Biswas & Parameswaran, arXiv:2302.07879] に委ねている。
- 非線形NNの粗視化が必要になるケースもありうる（例: [Oppenheim et al., arXiv:2311.17994]）。

### 読者として気づいた前提
- 入力は**熱平衡のモンテカルロ・サンプル（数万件）**であり、配位の同時分布から十分な i.i.d. サンプルが得られることを前提にしている。
- ブロック $\mathcal{V}$ と環境 $\mathcal{E}$（内径・外径・バッファ幅）の設計はハイパーパラメータで、本論文では問題構造（AB タイル）または固定のグラフ距離で与えている。
- ランダムグラフの検証は「二部グラフからわずかに外れた」植え込み構造を持つ、比較的扱いやすいケースに限定されている。

## 社内への示唆
- [[entities/企画書_A2A群協調]] では、本論文を参考文献 [9]「RSMIの非一様系への拡張」として引用し、RSMI-NE を群ガードレール（LAYER 4）のシード技術とする根拠の1つ（「並進対称性を持たない準結晶・ランダムグラフへの適用」）としている。Phase 1 の検証環境構築で「非一様グラフ拡張版」OSS として本論文のコードを使う計画。
  - 工場の AMR/AGV 搬送網や混流ラインは不規則グラフであり、本論文の「グラフ距離でブロック・環境・バッファを定義する」枠組みはそのまま適用候補になる。
  - 「場所ごとに最適なビット数が異なる」「粗視化後のスーパーグラフ接続を相関から決める」という性質は、企画書の【急所特定】【有効スーパーノードへの縮約】の技術的裏付けになりうる。
  - 補足 IV の Max-Cut 結果（GW 保証超え、局所探索より高速）は、企画書の【粗視化グラフ×最適化ソルバー／イジングマシン】構想と接点がある。
- [[entities/年計_27年度_知識シス室]] のガバナンス・ガードレール層（マルチエージェント協調技術）にも関連。

<open-q>
- 本論文は**静的グラフ・熱平衡サンプル**を前提とする。工場ログ（非平衡・時系列・構成変更で動的に変わるグラフ）へ適用する際、①時間方向の扱い、②Plug & Produce によるグラフ変更（論文が限界とする動的グラフ）への対応、③数万件規模の独立サンプルを稼働ログから確保できるか、を検証する必要がある。
- Max-Cut の性能はフラストレーションが小さい（植え込み構造に近い）場合に限られ、増大とともに低下する。社内の最適化問題がどの程度「植え込み構造」に近いかは要確認。
</open-q>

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
