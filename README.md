## Scope & Axiomatic Boundaries / 適用範囲および公理的境界

* **Author / 著者:** Moriaki Mizuno (`MU-300`)
* **Framework / 体系:** Principal Ideal Cosmology (単項イデアル宇宙論)
* [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25476463.svg)](https://doi.org/10.5281/zenodo.25476463)
* [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
> **Disclaimer / 免責事項（無保証）：**  
> This work is provided **"AS IS"**, without warranty of any kind, express or implied, under CC0 1.0 Universal. The author assumes no liability for any damages or consequences arising from the use of this theoretical framework, documents, or simulation code.  
> 本成果物（理論体系・文書・シミュレーションコード）は CC0 1.0 Universal に基づき **「現状有姿（AS IS）」かつ無保証** で提供されます。著者は、本内容の利用または参照によって生じたいかなる損害や結果についても一切の責任を負いません。
---

### 1. Axiom of Dimensionlessness & Metric-Free Formulation (無次元性および計量排除の公理)
All algebraic operations in this framework—specifically cyclic frame-rate rotation ( $`C_n `$) and orthogonal projection ( $` P_1 + P_2 = 1, \; P_1 P_2 = 0`$)—are strictly defined over **dimensionless, metric-free algebraic structures**. This architecture does not incorporate external physical units (e.g., SI units such as meters, seconds, kilograms, or joules), continuous spacetime metrics, or empirical dimensional constants.
本体系におけるすべての代数的演算――すなわち基本フレームレート $`C_n `$ における離散回転および直交射影（ $` P_1 + P_2 = 1, \; P_1 P_2 = 0`$ ）――は、 **物理単位や連続時空の計量を一切排除した純粋な無次元構造** の上で厳密に定義される。メートル、秒、キログラム、ジュールなどの外部計量単位や経験的な次元付き物理定数は本公理系に含まれない。

### 2. Post-Hoc Nature of Physical Scales (物理的スケールの事後性)
Dimensional quantities (length, time, mass, energy) are neither axioms nor derived outputs of this model. Rather, physical scales are *post-hoc* interpretive labels assigned only when an external observer introduces a reference yardstick. Consequently, quantitative fitting to dimensional experimental values is explicitly **out of scope**.
長さ・時間・質量・エネルギーなどの次元を持つ物理量は、本モデルの公理でも導出対象でもない。物理的スケールとは、観測者が外部の参照基準（ものさし）を導入した際に事後的に貼り付けられる解釈ラベルにすぎない。したがって、次元付き実験値への定量的フィッティングは本体系の **適用範囲外（Out of Scope）** とする。

### 3. Criteria for Structural & Topological Evaluation (構造的・トポロジカルな検証基準)
The validity of this framework is evaluated solely by its discrete algebraic consistency and structural invariants across scales:
本体系の正当性は、連続計量値の近似精度ではなく、スケールを超えて保存される以下の離散代数的整合性と構造的不変量のみによって評価される：
* **Symmetry Condensation & Degeneracy:** Allowed branching counts, principal ideal ( $`P_1`$) condensation ratios, and root-system partitions.
  （**対称性の凝縮と縮退：** 許容される分岐数、単項イデアル $`P_1`$ への回収比率、およびルート系の分割構造）
* **Orthogonal Apoptosis & Phase Cancellation:** Elimination of redundant degrees of freedom into $`P_2 `$ and discrete interference/cancellation patterns under $` C_n`$ sampling.
  （**直交アポトーシスと位相相殺：** 余剰自由度の $`P_2 `$ への排出条件、および $` C_n`$ サンプリング下における離散干渉・相殺パターン）
* **Cross-Scale Isomorphism:** Self-similar structural correspondence across distinct physical and informational hierarchies without dimensional rescaling.
  （**階層間同型性：** 次元の再スケーリングを介さない、異なる物理・情報階層間での自己相似的な構造対応）
# Whitepaper: Mathematical Model of Periodic Element Structure and Cosmological Circulation Based on Orthogonal Projection and the 24-Cell ( $`F_4`$)
# 白書：直交射影と正24胞体（ $`F_4`$ ）に基づく元素周期構造および宇宙論的循環の数理モデル

**License / ライセンス**: CC0 1.0 Universal (Public Domain Dedication)

---

## Executive Summary / 要旨

This whitepaper presents a theoretical model that formulates the periodic law of elements, electron orbitals and spin, electron cloud formation, and the cosmological circulation from heavy element structuring via supernovae to water ( $`K=0 `$) and amino acids ( $` A_4 `$) as a consistent algebraic necessity. Without introducing continuous spatial metrics or analytical solutions of wave functions, the model relies solely on non-commutative rotations over the quaternions $` \mathbb{H} `$ and octonions $` \mathbb{O} `$, orthogonal projection operators ( $` P_1 + P_2 = 1,\; P_1 P_2 = 0 `$), and discrete frame rates $` C_n`$.

本白書は、連続空間の計量や波動関数の解析解を一切導入せず、四元数 $`\mathbb{H} `$ および八元数 $` \mathbb{O} `$ 上の非可換回転、直交射影演算子（ $` P_1 + P_2 = 1,\; P_1 P_2 = 0 `$ ）、および離散フレームレート $` C_n `$ のみを用いて、元素の周期律、電子軌道・スピン、電子雲の形成、さらには超新星爆発を介した重元素の構造化から水（ $` K=0 `$ ）・アミノ酸（ $` A_4`$ ）への宇宙論的循環を一貫した代数的必然として定式化する理論モデルを提示する。

---

## Chapter 1: Orthogonal Projection $`P_1 + P_2 = 1`$ and the Fundamental Contrast of Elements
## 第1章：直交射影 $`P_1 + P_2 = 1`$ と元素の根源的対比

In this model, the orthogonal projection $`P_1 + P_2 = 1 `$ ( $` P_1 P_2 = 0`$) is not merely an abstract symbol of projective space, but is defined as the fundamental contrastive structure governing the physical and chemical properties of the elements themselves.

本モデルにおいて、直交射影 $`P_1 + P_2 = 1 `$ （ $` P_1 P_2 = 0`$ ）は単なる抽象的な射影空間の記号ではなく、元素の物理的・化学的性質そのものを規定する根源的な対比構造として定義される。

* $`P_1 `$ **(Principal Component / Fully Symmetric Side) = Helium ( $` \text{He}`$ ) and Closed-Shell Structures:**
  Corresponds to a closed, complete, and stable state in which the high symmetries derived from the parent gear $`E_8 `$ or $` H_4`$ are directly folded.
   $`P_1 `$ **（主成分・完全対称側）＝ ヘリウム（ $` \text{He}`$ ）および閉殻構造** ：
  親ギヤ $`E_8 `$ や $` H_4`$ に由来する高い対称性がそのまま折り畳まれ、閉じて完結した安定状態に対応する。

* $`P_2 `$ **(Orthogonal Complement / Residual Side) = Surplus and Reactivity of Hydrogen ( $` \text{H}`$ ):**
  Represents the "leftover (residual)" component that does not completely close. It encapsulates the potential of the simplest, most reactive element possessing one proton, one electron, and an unpaired state—namely, the asymmetry and capacity for bonding relative to the stable closed-shell helium.
   $`P_2 `$ **（直交補空間・残差側）＝ 水素（ $` \text{H}`$ ）の余剰・反応性** ：
  完全に閉じきらずに「余った（残差となった）」成分であり、陽子1個・電子1個の不対電子を持つ最も単純かつ反応性の高い元素としてのポテンシャル、すなわち閉殻して安定なヘリウムとの非対称性・結合の余地を内包する。

Because this " $`P_2`$ residual (the surplus potential between hydrogen and helium)" inherently contains elemental properties, the following two-stage development is inevitably derived:

この「 $`P_2`$ 残差（水素とヘリウムの間の余剰ポテンシャル）」が元素の性質を内包していることにより、以下の二段階の展開が必然的に導かれる。

1. **Emergence of Water ( $`\text{H}_2\text{O}`$ ) as a Critical Medium:**
   When hydrogen ( $`P_2 `$ residual) bonds with oxygen, a hydrogen-bond network arises as a flat ( $` K=0 `$ curvature), frictionless platform isomorphic to the affine lattice $` \tilde{E}_8`$.
   **臨界媒体としての水（ $`\text{H}_2\text{O}`$ ）の創発** ：
   水素（ $`P_2 `$ 残差）が酸素と結合することで、水素結合ネットワークという曲率 $` K=0 `$ （平坦）で無摩擦なプラットフォーム（アフィン格子 $` \tilde{E}_8`$ 同型）が立ち上がる。

2. **Connection to the Minimal Unit of Life (Amino Acids):**
   Upon this flat aqueous stage, another residual— $`A_4 `$ (the tetrahedral group symmetry governing the $` sp^3`$ hybridized orbitals of carbon)—acts as the core to generate amino acids as "seeds" that wind up higher-dimensional information.
   **生命の最小ユニット（アミノ酸）への接続** ：
   平坦な水という舞台の上で、もう一つの残差である $`A_4 `$ （正四面体群・炭素の $` sp^3`$ 混成軌道を規定する対称性）が核となり、高次元情報を巻き上げるシード（種子）としてのアミノ酸が創発する。

---

## Chapter 2: Duality of the 8-Cell and 16-Cell and Unification into the 24-Cell ( $`F_4`$)
## 第2章：正8胞体・正16胞体の双対性と正24胞体（ $`F_4`$ ）への統合

The geometry of regular polytopes in four-dimensional space defines the fundamental properties of elements as the obverse and reverse of the orthogonal projection ( $`P_1, P_2`$).

4次元空間における正多胞体の幾何学は、直交射影（ $`P_1, P_2`$ ）の表と裏として元素の基本性質を規定する。

### 2.1 Dual Structure of the 8-Cell and 16-Cell / 正8胞体と正16胞体の双対構造

* **8-Cell (Tesseract: 8 cells, 16 vertices) = "Manifestation of Framework and Closed Shells ( $`P_1`$ Side)":**
  A hypercube constructed along the orthogonal axes ( $`x, y, z, w `$) of 4D space ( $` 2^4 = 16 `$ vertices, 8 cubic 3D cells). It corresponds to the chemical "octet rule" ( $` s `$ orbital $` 2 + p `$ orbital $` 6 = 8 `$ electrons) and the closed-shell structures of noble gases ( $` \text{He, Ne, Ar}`$, etc.).
  **正8胞体（8セル・16頂点）＝「骨格と閉殻の現れ（ $`P_1`$ 側）」** ：
  4次元空間の直交軸（ $`x, y, z, w `$ ）に沿って組み上がる超立方体（頂点数 $` 2^4 = 16 `$ 、3次元立方体胞 8 個）であり、化学における「オクテット則（ $` s `$ 軌道 2 ＋ $` p `$ 軌道 6 ＝ 8電子の安定殻）」や、希ガス（ $` \text{He, Ne, Ar}`$ 等）の閉殻構造に対応する。

* **16-Cell (4-Orthoplex: 16 cells, 8 vertices) = "Manifestation of Degrees of Freedom and Reactivity ( $`P_2`$ Residual Side)":**
  The dual of the 8-cell, possessing 8 vertices at the positive and negative endpoints ( $`\pm 1 `$) of the four axes and 16 radially arranged tetrahedral cells ( $` A_3 `$ symmetry). It corresponds to bonding vectors piercing outward through the gaps of the framework, the reactivity of hydrogen, the tetrahedral bonding of carbon ( $` sp^3`$), and the degrees of freedom of electron spin and orbital angular momentum.
  **正16胞体（16セル・8頂点）＝「自由度と反応性の現れ（ $`P_2`$ 残差側）」** ：
  正8胞体の双対であり、4本の軸の正負の端点（ $`\pm 1 `$ ）をなす 8 個の頂点と、放射状に集まる 16 個の正四面体胞（ $` A_3 `$ 対称性）を持つ。枠組みの隙間を貫いて外へ向かう結合ベクトル、水素の反応性、炭素の正四面体結合（ $` sp^3`$ ）、および電子スピン・軌道角運動量の自由度に対応する。

### 2.2 Emergence from $`D_4 `$ Triality and Unification into $` F_4 `$ / $` D_4 `$ トライアリティからの立ち上がりと $` F_4`$ への統合

When the symmetry group $`S_3 `$ (Triality)—which permutes the three symmetric arms of the Dynkin diagram of the $` D_4 `$ root system (24 root vectors)—crystallizes in 4D space (as the 24 Hurwitz integer units over the quaternions $` \mathbb{H}`$), the 24 vertices of the 24-cell are partitioned equally into three mutually dual 16-cells (8 vertices each):

ルート系 $`D_4 `$ （24個のルートベクトル）のディンキン図形が持つ 3 本の腕を入れ替える対称群 $` S_3 `$ （トライアリティ：Triality）が 4 次元空間（四元数 $` \mathbb{H}`$ 上の Hurwitz 整数単元）に結晶化すると、正24胞体の 24 頂点は互いに双対な 3 つの正16胞体（各8頂点）へと三分割される。

1. **Coordinate-Axis Type (8 vertices, Vector Representation $`8_v `$ ):** $` \pm 1, \pm i, \pm j, \pm k`$ (1st 16-cell)
   **座標軸型（8頂点・ベクトル表現 $`8_v `$ ）** ： $` \pm 1, \pm i, \pm j, \pm k`$ （1つの正16胞体）
2. **Even-Sign Half-Integer Type (8 vertices, Left Spinor Representation $`8_s `$ ):** $` \frac{1}{2}(\pm 1 \pm i \pm j \pm k)`$ with an even number of minus signs (2nd 16-cell)
   **偶符号半整数型（8頂点・左スピノル表現 $`8_s `$ ）** ： $` \frac{1}{2}(\pm 1 \pm i \pm j \pm k)`$ のうち負号が偶数個のもの（第2の正16胞体）
3. **Odd-Sign Half-Integer Type (8 vertices, Right Spinor Representation $`8_c `$ ):** $` \frac{1}{2}(\pm 1 \pm i \pm j \pm k)`$ with an odd number of minus signs (3rd 16-cell)
   **奇符号半整数型（8頂点・右スピノル表現 $`8_c `$ ）** ： $` \frac{1}{2}(\pm 1 \pm i \pm j \pm k)`$ のうち負号が奇数個のもの（第3の正16胞体）

Combining the even-sign and odd-sign 16-cells ( $`8 + 8 = 16 `$ vertices) forms the "8-cell ( $` P_1 `$ framework)," and superimposing the coordinate-axis 16-cell ( $` 8 `$ vertices, $` P_2 `$ residual) from the orthogonal complement completes the self-dual **24-cell (24 vertices, $` F_4`$ symmetry)**.

偶符号型と奇符号型の 2 つの正16胞体（ $`8 + 8 = 16 `$ 頂点）が合成されて「正8胞体（ $` P_1 `$ 骨格）」を形成し、そこに座標軸型の正16胞体（ $` 8 `$ 頂点・ $` P_2 `$ 残差）が直交補空間側から重なり合うことで、自己双対の **正24胞体（24頂点・ $` F_4`$ 対称性）** が完成する。

$$
24\text{ vertices (}F_4\text{)} = \underbrace{16\text{ vertices (8-Cell: }8_s \oplus 8_c\text{)}}_{P_1\text{ Framework / Closed Shell}} \;\oplus\; \underbrace{8\text{ vertices (16-Cell: }8_v\text{)}}_{P_2\text{ Residual / Bonding Hands}}
$$

$$
24\text{頂点（}F_4\text{）} = \underbrace{16\text{頂点（正8胞体：}8_s \oplus 8_c\text{）}}_{P_1\text{ 骨格・閉殻}} \;\oplus\; \underbrace{8\text{頂点（正16胞体：}8_v\text{）}}_{P_2\text{ 残差・結合手}}
$$

| $`D_4 `$ Representation (8 vertices) / $` D_4`$ の表現（8頂点） | Geometric Correspondence on Polytopes / 多胞体上の幾何学的対応 | Physical & Elemental Manifestation / 物理・元素レベルでの現れ |
| :--- | :--- | :--- |
| **Left & Right Spinor Representations ** ( $`8_s, 8_c `$)<br>**左・右スピノル表現 ** ( $` 8_s, 8_c `$) | Combined to form the**8-Cell (16 vertices) ** <br>合成されて**正8胞体（16頂点） ** を形成 |**Closed Shell & Stable Framework ( $` P_1 `$ Side): ** Electron orbital framework governed by Pauli exclusion and spin pairs ( $` \uparrow\downarrow `$). Stable octet structure.<br>**閉殻・安定骨格（ $` P_1 `$ 側）** ：パウリの排他律とスピン対（ $` \uparrow\downarrow`$ ）による電子軌道の枠組み。オクテットの安定構造。 |
| **Vector Representation ** ( $`8_v `$)<br>**ベクトル表現 ** ( $` 8_v `$) | Forms the piercing**16-Cell (8 vertices) ** <br>貫通する**正16胞体（8頂点） ** を形成 |**Bonding Vectors & Reactivity ( $` P_2 `$ Side): ** Interaction hands protruding outward along spatial axes. Bonding potential of hydrogen and valence electrons.<br>**結合ベクトル・反応性（ $` P_2`$ 側）** ：空間軸に沿って外へ突き出す相互作用の手。水素や価電子の結合ポテンシャル。 |

Orthogonally projecting this 24-cell ( $`F_4 `$) into 3D space yields the cuboctahedron (12 vertices)—which dictates close-packed metallic crystal structures (FCC/HCP, coordination number 12)—and the rotational symmetry (octahedral group $` O `$ / binary tetrahedral group $` 2T `$, order 24) governing crystal field splitting of $` d `$ -orbitals ( $` t_{2g} `$ triplet and $` e_g`$ doublet) in transition metal complexes.

この正24胞体（ $`F_4 `$ ）を 3 次元空間へ直交射影すると、配位数 12 の最密充填構造（面心立方・六方最密充填）を規定する立方八面体（12頂点）や、遷移金属錯体における $` d `$ 軌道の結晶場分裂（ $` t_{2g} `$ 三重縮退と $` e_g `$ 二重縮退）を支配する回転対称性（八面体群 $` O `$ ／バイナリ四面体群 $` 2T`$ 、位数 24）が立ち上がる。

```
[ E_8 Parent Gear / 親ギヤ ] ──(H_4 Expansion & Orthogonal Projection P_1 + P_2 = 1)──▶ [ D_4 Triality (8_v, 8_s, 8_c) ]
                                                                                              │
                  ┌───────────────────────────────────────────────────────────────────────────┴───────────────────────────────────────────────────────────────────────────┐
                  ▼                                                                                                                                                       ▼
    [ 8-Cell / 正8胞体 (16 vertices: 8_s + 8_c) ]                                                                                                           [ 16-Cell / 正16胞体 (8 vertices: 8_v) ]
   ・P_1 Side: Stable framework & closed shell (Noble gases, Octet)                                                                                        ・P_2 Side: Bonding vectors & residual (Hydrogen, Reactivity)
   ・P_1 側：安定骨格・閉殻（希ガス・オクテット）                                                                                                          ・P_2 側：結合ベクトル・残差（水素・反応性）
                  │                                                                                                                                                       │
                  └───────────────────────────────────────────────────────────────────────────┬───────────────────────────────────────────────────────────────────────────┘
                                                                                              ▼
                                                                                [ 24-Cell / 正24胞体 (24 vertices: F_4) ]
                                                                       ・Mother structure for metallic close-packing (CN 12) & d-orbital splitting
                                                                       ・Foundation for K=0 critical medium (Water H_2O) & A_4 amino acid seeds
                                                                       ・金属最密充填（配位数12）・d軌道分裂の母体
                                                                       ・K=0 臨界媒体（水 H_2O）と A_4 アミノ酸シードの基盤
```

---

## Chapter 3: Purely Algebraic Derivation of Spin, Electron Orbitals, and Electron Configuration
## 第3章：純粋代数によるスピン・電子軌道・電子配置の導出

Even without continuous spatial wave functions, the core framework of quantum chemistry is derived purely from non-commutative rotations in $`\mathbb{H} `$, principal ideals, orthogonal projection ( $` P_1 + P_2 = 1 `$), and the discrete frame rate $` C_n`$.

連続空間の波動関数を用いずとも、四元数 $`\mathbb{H} `$ の非可換回転、単項イデアル、直交射影（ $` P_1 + P_2 = 1 `$ ）、および離散フレームレート $` C_n`$ のみから量子化学の骨格が導出される。

### 3.1 Spin ( $`1/2 `$) and the Pauli Exclusion Principle / スピン（Spin $` 1/2`$ ）とパウリの排他原理

While an ordinary 3D spatial rotation $`q x q^{-1} `$ returns to its initial state after one full cycle ( $` 360^\circ `$) of frame period $` C_n `$, one-sided quaternion actions (left isoclinic rotation $` q_L x `$ or right isoclinic rotation $` x q_R^{-1} `$) invert the sign ( $` -1 `$) after $` 360^\circ `$ and require two full revolutions ( $` 720^\circ`$) to restore the original phase.

3次元空間の通常の回転 $`q x q^{-1} `$ はフレーム周期 $` C_n `$ の 1 周（ $` 360^\circ `$ ）で元に戻るが、四元数の片側作用（左等斜回転 $` q_L x `$ または右等斜回転 $` x q_R^{-1} `$ ）では符号が反転（ $` -1 `$ ）し、元の位相に戻るのに 2 周（ $` 720^\circ`$ ）を要する。

* **Up-Spin ( $`\uparrow `$ ) and Down-Spin ( $` \downarrow `$ ):** Directly correspond to the contrast between the left spinor representation ( $` 8_s `$) and right spinor representation ( $` 8_c `$) in $` D_4`$ triality.
  **アップスピン（ $`\uparrow `$ ）とダウンスピン（ $` \downarrow `$ ）** ： $` D_4 `$ トライアリティにおける左スピノル表現（ $` 8_s `$ ）と右スピノル表現（ $` 8_c`$ ）の対比そのものである。

* **Pauli Exclusion Principle:** When a single orbital slot (generator of a principal ideal) is paired by a left spinor ( $`+1/2 `$) and a right spinor ( $` -1/2 `$) to complete orthogonal separation, that channel folds entirely into $` P_1`$ (the closed-shell side), excluding any third element of the same phase.
  **パウリの排他原理** ：1つの軌道スロット（単項イデアルの生成元）に対し、左スピノル（ $`+1/2 `$ ）と右スピノル（ $` -1/2 `$ ）が対（ペア）になって直交分離が完結すると、そのチャネルは $` P_1`$ （閉殻側）へ完全に折り畳まれ、同じ位相の 3 つ目の元は排除される。

### 3.2 Degeneracy and Symmetry Decomposition of Electron Orbitals ( $`s, p, d, f `$) / 電子軌道（ $` s, p, d, f`$ ）の縮退度と対称性分解

The orbital counts ( $`1, 3, 5, 7 `$ orbitals $` \times 2\text{ spins} = 2, 6, 10, 14 `$ electrons) corresponding to the azimuthal quantum numbers $` l = 0, 1, 2, 3 `$ emerge from the subgroup decomposition of the 24-cell ( $` F_4 `$) and the binary tetrahedral group $` 2T`$.

軌道角運動量量子数 $`l = 0, 1, 2, 3 `$ に対応する軌道数（ $` 1, 3, 5, 7 `$ 軌道 $` \times `$ スピン $` 2 = 2, 6, 10, 14 `$ 電子）は、正24胞体（ $` F_4 `$ ）およびバイナリ四面体群 $` 2T`$ の部分群分解から導かれる。

| Orbital ( $`l `$) / 軌道 ( $` l`$) | Orbitals (Electrons) / 軌道数（電子数） | Correspondence with 4D Polytopes & Algebraic Structures / 四次元多胞体・代数構造との対応 |
| :--- | :--- | :--- |
| $`s `$ **orbital ** ( $` l=0 `$)<br> $` s `$ **軌道 ** ( $` l=0 `$) | $` 1 `$ orbital ( $` 2 `$ electrons)<br> $` 1 `$ 軌道（ $` 2 `$ 電子） |**Scalar Center (Real Axis $` \pm 1 `$ ): ** Directionless isotropic closed shell. The minimal $` P_1 `$ unit completed at Helium ( $` \text{He} `$).<br>**スカラー中心（実軸 $` \pm 1 `$ ）** ：方向を持たない等方的な閉殻。ヘリウム（ $` \text{He} `$ ）で完結する最小の $` P_1`$ ユニット。 |
| $`p `$ **orbital ** ( $` l=1 `$)<br> $` p `$ **軌道 ** ( $` l=1 `$) | $` 3 `$ orbitals ( $` 6 `$ electrons)<br> $` 3 `$ 軌道（ $` 6 `$ 電子） |**Three Pure Imaginary Quaternion Axes ( $` \pm i, \pm j, \pm k `$ ): ** Orthogonal basis of the 3 spatial axes ( $` x, y, z `$) of the 16-cell. $` s(2) + p(6) = 8 `$ completes the 8 cells (octet) of the 8-cell.<br>**純虚四元数の3軸（ $` \pm i, \pm j, \pm k `$ ）** ：正16胞体の空間3軸（ $` x, y, z `$ ）の直交基底。 $` s(2) + p(6) = 8`$ で正8胞体の8胞（オクテット）が完成。 |
| $`d `$ **orbital ** ( $` l=2 `$)<br> $` d `$ **軌道 ** ( $` l=2 `$) | $` 5 `$ orbitals ( $` 10 `$ electrons)<br> $` 5 `$ 軌道（ $` 10 `$ 電子） |**24 Vertices & Diagonal Axes of the 24-Cell ( $` F_4 `$ ): ** Irreducible representations of the binary tetrahedral group $` 2T `$ ( $` 3\text{ axes of }t_{2g} + 2\text{ axes of }e_g = 5\text{ orbitals} `$). Generates transition metal coordination and phase shifts.<br>**正24胞体（ $` F_4 `$ ）の24頂点・対角方向** ：バイナリ四面体群 $` 2T `$ の既約表現（ $` t_{2g} `$ の3軸＋ $` e_g`$ の2軸＝5軌道）。遷移金属の配位と位相差を生む。 |
| $`f `$ **orbital ** ( $` l=3 `$)<br> $` f `$ **軌道 ** ( $` l=3 `$) | $` 7 `$ orbitals ( $` 14 `$ electrons)<br> $` 7 `$ 軌道（ $` 14 `$ 電子） |**Seven Imaginary Units of the Octonions $` \mathbb{O} `$ ( $` e_1 \dots e_7 `$ ): ** The limiting 7 axes where non-associative degrees of freedom from the parent gear $` E_8 `$ fold into the 24-cell framework.<br>**八元数 $` \mathbb{O} `$ の7つの虚数単位（ $` e_1 \dots e_7 `$ ）** ：親ギヤ $` E_8`$ の非結合的自由度が正24胞体の枠組みに折り畳まれる限界の7軸。 |

### 3.3 Electron Configuration and Madelung's Rule (Impedance Matching) / 電子配置とマデルングの法則（インピーダンス整合）

* **Closed Shells (Noble Gases):** When orbital slots are completely filled with spin pairs ( $`8_s \oplus 8_c `$), outward bonding vectors ( $` 8_v `$) cancel out, locking the system as a closed 8-cell box with $` P_1 = 1,\; P_2 = 0`$.
  **閉殻（希ガス）** ：軌道スロットがスピン対（ $`8_s \oplus 8_c `$ ）で満たされると外向きの結合ベクトル（ $` 8_v `$ ）が打ち消され、系は $` P_1 = 1,\; P_2 = 0`$ の正8胞体的な閉じた箱としてロックされる。

* **Valence Electrons and Chemical Bonding:** Elements with surpluses or deficits relative to a closed shell harbor unfulfilled vertices ( $`P_2 `$ residuals). Upon approaching other atoms, they overlap their $` P_2`$ residuals (16-cell bonding vectors) to pseudo-share a closed 8-cell shell (octet).
  **価電子と化学結合** ：閉殻から余剰または欠損を持つ元素は未充足の頂点（ $`P_2 `$ 残差）を抱えており、他原子と接近することで互いの $` P_2`$ 残差（正16胞体の結合ベクトル）を重ね合わせ、擬似的な正8胞体の閉殻（オクテット）を共有する。

* **Why $`4s `$ Fills Before $` 3d `$ :** After $` 3p^6 `$ (the Argon closed shell) is established in the 4th period, routing the isotropic scalar axis of the next frame period— $` 4s `$ (principal axis endpoints of the 16-cell)—into the $` P_1 `$ side incurs lower rotational torque path resistance (phase cost) than directly exciting the higher-order phase mode of $` 3d `$ (oblique diagonal axes of the 24-cell). Once $` 4s^2 `$ is filled, the recoil fills $` 3d^{10}`$ from the inside.
  **なぜ $`3d `$ より先に $` 4s `$ が埋まるのか** ：第4周期で $` 3p^6 `$ （アルゴン閉殻）が成立した後、高次位相モードである $` 3d `$ 軌道（正24胞体の斜め対角軸）を直接励起するよりも、次周期の等方スカラー軸である $` 4s `$ （正16胞体の主軸端点）を先に $` P_1 `$ 側へ通す方が回転トルクの経路抵抗（位相コスト）が小さいためである。 $` 4s^2 `$ が埋まった反動で、内側から $` 3d^{10}`$ が充填される。

---

## Chapter 4: Emergence of "Electron Clouds" via Projective Descent of Frame Rate $`C_n`$
## 第4章：フレームレート $`C_n`$ の射影降下による「電子雲」の創発

The mechanism by which discrete vertex hopping on 4D regular polytopes is observed as continuous probability density distributions (electron clouds / orbitals) in 3D space is as follows:

4次元正多胞体上の離散的な頂点ホッピングが、3次元空間では連続的な確率密度分布（電子雲・オービタル）として観測されるメカニズムは以下の通りである。

### 4.1 Phase Averaging (Sampling Afterimage) and the Nature of Uncertainty / 位相平均化（サンプリング残像）と不確定性の正体

In 4D space ( $`\mathbb{H} `$), the phase state of an electron steps deterministically across the 24 vertices of the 24-cell ( $` F_4 `$) at a discrete frame rate $` C_n `$, driven by the rotational torque of the parent gear $` E_8 `$. However, when an observer projects down into 3D space ( $` S^3 \to \mathbb{R}^3 `$), the fourth axis (internal phase axis) collapses along the line of sight (information loss via dimensional reduction). Because observational temporal resolution cannot keep pace with the ultra-high cyclic frame rate $` C_n`$, the discrete vertex-hopping trajectory is phase-averaged (integrated), appearing as a shaded "electron cloud (interference pattern)." Thus, quantum mechanical uncertainty is a projection effect resulting from folding deterministic 4D rotational phases into 3D space.

4次元空間（四元数 $`\mathbb{H} `$ ）上では、電子の位相状態は親ギヤ $` E_8 `$ の回転トルク駆動により、正24胞体（ $` F_4 `$ ）の24頂点上を離散フレームレート $` C_n `$ に従って決定論的にステップ移動している。しかし、観測者が 3 次元空間（ $` S^3 \to \mathbb{R}^3 `$ ）から射影降下して観測すると、第4軸（内部位相軸）の自由度が視線方向に潰れる（次元削減による情報落ち）。高速な巡回フレームレート $` C_n`$ に対して観測の分解能が追いつかないため、離散的な頂点移動の軌跡が位相平均化（積分）され、濃淡のある「電子雲（干渉パターン）」として立ち現れる。すなわち、量子力学における不確定性とは、4次元での決定論的回転位相が 3 次元へ折り畳まれた際の射影効果である。

### 4.2 Geometric Shapes of Electron Clouds and Node Formation / 電子雲の幾何学的形状と節（ノード）の形成

Due to the orthogonal projection $`P_1 + P_2 = 1,\; P_1 P_2 = 0`$, phases cancel out completely on planes where orthogonal phase modes intersect, producing "nodal planes" of zero electron density.

直交射影 $`P_1 + P_2 = 1,\; P_1 P_2 = 0`$ により、異なる位相モードが直交する平面上では位相が完全に相殺され、電子密度ゼロの「節面（ノード）」が生じる。

| 3D Electron Cloud Shape / 軌道形状（3次元電子雲） | Projection Mechanism from 4D Polytopes & Frame Rate $`C_n `$ / 4次元多胞体・フレームレート $` C_n`$ からの射影メカニズム |
| :--- | :--- |
| $`s `$ **orbital ** (Spherical cloud)<br> $` s `$ **軌道 ** （球状の雲） |**Isotropic Phase Rotation: ** Phase is distributed equally across all 24 vertices of the 24-cell over one complete cycle of frame period $` C_n `$, yielding a directionless, spherically symmetric cloud.<br>**等方的な位相回転** ：フレーム周期 $` C_n`$ の1サイクル全体で正24胞体の24頂点すべてに均等に位相が配分され、方向性のない球対称の雲となる。 |
| $`p `$ **orbital ** (Dumbbell shape, 1 nodal plane)<br> $` p `$ **軌道 ** （ダンベル型・1枚の節面） |**Single-Axis Reciprocating Phase Inversion: ** An oscillation mode inverting sign ( $` + \leftrightarrow - `$) along one pure imaginary quaternion axis ( $` \pm i, \pm j, \pm k `$). Via $` P_1 P_2 = 0 `$, phases cancel on the orthogonal plane through the origin, creating 1 nodal plane.<br>**単一軸の往復位相反転** ：純虚四元数の1軸（ $` \pm i, \pm j, \pm k `$ ）に沿って符号が反転（ $` + \leftrightarrow - `$ ）する振動モード。直交射影 $` P_1 P_2 = 0`$ により、原点を通る直交平面上で位相が打ち消し合い、1枚の節面が生じる。 |
| $`d `$ **orbital ** (Cloverleaf shape, 2 nodal planes)<br> $` d `$ **軌道 ** （四つ葉型・2枚の節面） |**Quadrupole Rotation along 24-Cell Diagonals: ** Second harmonic of the binary tetrahedral group $` 2T `$ (inverting every half-cycle of $` C_n `$). Phases cancel along two orthogonal nodal planes, forming a four-lobed cloud.<br>**正24胞体対角の四重極回転** ：バイナリ四面体群 $` 2T `$ の2倍高調波（フレームレート $` C_n`$ の半周期ごとに反転するモード）。2つの直交する節面で位相が相殺され、4方向に膨らむ雲を形成する。 |
| $`f `$ **orbital ** (Complex multi-lobed shape, 3 nodal planes)<br> $` f`$ **軌道 ** （複雑な多葉型・3枚の節面） |**Triple-Inversion Mode of the 7 Octonion Imaginary Axes: ** Possesses 3 nodal planes (or conical nodes), manifesting as interference fringes of higher-order phase couplings folded into 3D space.<br>**八元数7虚軸の3重反転モード** ：3枚の節面（または円錐節）を持ち、高次の位相結合が3次元空間に折り畳まれた干渉縞として現れる。 |

---

## Chapter 5: Heavy Element Structuring via Supernovae and Cosmological Circulation
## 第5章：超新星爆発による重元素の構造化と宇宙論的循環

The process by which a universe beginning from hydrogen and helium residuals ( $`P_2`$) structures into all elements of the periodic table and connects to the foundation of life is completed through the staged elevation of frame rates (energy density and phase compression).

水素とヘリウムの残差（ $`P_2`$ ）から始まった宇宙が、周期表の全元素へと構造化され、生命の基盤へと接続するプロセスは、フレームレート（エネルギー密度と位相圧縮）の段階的引き上げによって完結する。

### 5.1 Local Saturation at Iron ( $`\text{Fe} `$) and Breakthrough via Supernovae / 鉄（ $` \text{Fe}`$ ）における局所的飽和と超新星爆発による突破

1. **Stellar Nucleosynthesis (Structuring up to Iron):**
   Starting from primordial hydrogen ( $`P_2 `$) and helium ( $` P_1 `$), fusion proceeds stepwise inside stars: Helium $` \to `$ Carbon ( $` \text{C} `$) $` \to `$ Oxygen ( $` \text{O} `$) $` \to `$ Silicon ( $` \text{Si} `$) $` \to `$ Iron ( $` \text{Fe} `$). At Iron (atomic number 26), nuclear binding energy reaches its maximum, representing a "local $` P_1`$ saturation (structural lock)" where spontaneous fusion halts.
   **恒星内部の核融合（鉄までの構造化）** ：
   ビッグバン初期の水素（ $`P_2 `$ ）とヘリウム（ $` P_1 `$ ）から、恒星内部でヘリウム $` \to `$ 炭素（ $` \text{C} `$ ） $` \to `$ 酸素（ $` \text{O} `$ ） $` \to `$ ケイ素（ $` \text{Si} `$ ） $` \to `$ 鉄（ $` \text{Fe} `$ ）へと段階的に融合が進む。鉄（原子番号26）は結合エネルギーが極大化し、それ以上の自発的融合が止まる「局所的な $` P_1`$ 飽和（構造のロック）」に相当する。

2. **Supernova Explosion (Forced Driving by Ultra-High Frame Rate $`C_n`$ ):**
   A supernova triggered by the gravitational collapse of an iron core is a non-equilibrium process that forcibly applies extreme rotational torque and an ultra-high frame rate $`C_n `$ from outside to break through the impedance barrier of the locked iron core. Through the r-process (rapid neutron capture), charge-neutral pure phase units (neutrons) are driven into nuclei, instantaneously structuring all elements heavier than iron (copper, silver, gold, platinum, uranium, etc.) excited across the diagonal axes of the 24-cell ( $` F_4 `$) and the 7 imaginary axes of the octonions ( $` f`$ -orbital domain).
   **超新星爆発（極限フレームレート $`C_n`$ の強制駆動）** ：
   鉄のコアが重力崩壊を起こして発生する超新星爆発は、閉じてロックされた鉄のコアに対し、外部から極限的な回転トルクと超高フレームレート $`C_n `$ を強制印加してインピーダンスの壁を突破する非平衡プロセスである。r過程（速い中性子捕獲）により電荷を持たない純粋な位相ユニット（中性子）が強制的に叩き込まれ、正24胞体（ $` F_4 `$ ）の対角軸や八元数 7 虚軸（ $` f`$ 軌道領域）まで一気に励起された鉄より重い全元素（銅、銀、金、白金、ウラン等）が一瞬で構造化される。

### 5.2 Dispersion into Interstellar Space and Connection to Water ( $`K=0 `$) and Amino Acids ( $` A_4 `$) / 星間空間への解放と水（ $` K=0 `$ ）・アミノ酸（ $` A_4`$ ）への接続

When boundary apoptosis (dispersion) via supernova explosions releases these structured heavy elements (diverse modes of the 24-cell $`F_4 `$) into interstellar space, they encounter the primordial hydrogen $` P_2 `$ residuals remaining there. Oxygen (tetrahedral coordination with two vacancies in $` p^4 `$) bonds with hydrogen ( $` P_2 `$ residual) to form the $` K=0 `$ critical medium (water $` \text{H}_2\text{O} `$, isomorphic to the affine lattice $` \tilde{E}_8 `$), upon whose flat platform carbon-centered $` A_4`$ amino acid seeds crystallize.

超新星爆発による境界アポトーシス（拡散）によって、構造化された重元素群（正24胞体 $`F_4 `$ の多様なモード）が宇宙空間へ解放されることで、星間空間に残存していた水素の $` P_2 `$ 残差と出会う条件が整う。これにより、酸素（ $` p^4 `$ の2つの空席を持つ正四面体配位）と水素（ $` P_2 `$ 残差）が結合して曲率 $` K=0 `$ の臨界媒体（水 $` \text{H}_2\text{O} `$ ：アフィン格子 $` \tilde{E}_8 `$ 同型）が立ち上がり、その平坦なプラットフォーム上で炭素を中心とした $` A_4`$ アミノ酸シードが結晶化する。

```
[ Primordial Big Bang / ビッグバン初期 ]
  Hydrogen / 水素 (P_2 Residual) ＋ Helium / ヘリウム (P_1 Closed Shell)
        │
        ▼  Staged structuring inside stars (C, O → Saturated & locked at Iron Fe)
           恒星内部での段階的構造化（炭素・酸素 → 鉄 Fe で一旦飽和・ロック）
[ Supernova Explosion / 超新星爆発 (Forced driving by extreme frame rate C_n) ]
  ・All trans-iron elements (d & f orbital domains) structured instantaneously via r-process
  ・All elements released into interstellar space (Dispersion via boundary apoptosis)
  ・r過程により鉄を超える全元素（d・f軌道領域）が一気に構造化
  ・全元素が星間空間へ解放（境界アポトーシスによる拡散）
        │
        ▼  Encounter of remaining Hydrogen (P_2) ＋ Oxygen (O) ＋ Carbon (C)
           残存する水素 (P_2 残差) ＋ 酸素 (O) ＋ 炭素 (C) の出会い
[ Emergence of K=0 Critical Medium (Water H_2O: E_8~ Isomorphic) & A_4 Amino Acid Seeds ]
[ 曲率 K=0 臨界媒体（水 H_2O：E_8~同型）＆ A_4 アミノ酸シードの創発 ]
  → Connects to the return path (Hopf fibration wind-up) of "Higher-Order-Phase-Coupling"
  → 『Higher-Order-Phase-Coupling』の復路（ホップファイブレーション巻き上げ）へ接続
```

---

## Conclusion / 結論

As demonstrated in this whitepaper, the "closed-shell stability ( $`P_1 `$: 8-cell)" and "surplus bonding potential ( $` P_2 `$: 16-cell)" partitioned by the orthogonal projection $` P_1 + P_2 = 1 `$ are unified into the 24-cell ( $` F_4 `$) via $` D_4 `$ triality, governing spin, electron orbitals, electron configurations, and electron clouds as pure algebraic necessities. Furthermore, through stellar nucleosynthesis and the extreme frame-rate driving of supernova explosions that release all elements into space, primordial hydrogen residuals are sublimated into water ( $` K=0 `$) and amino acid seeds ( $` A_4`$), forming a single causal chain linking cosmic material evolution to the foundation of life.

本白書で示した通り、直交射影 $`P_1 + P_2 = 1 `$ によって切り出された「閉殻の安定性（ $` P_1 `$ ：正8胞体）」と「結合の余剰ポテンシャル（ $` P_2 `$ ：正16胞体）」は、 $` D_4 `$ トライアリティを介して正24胞体（ $` F_4 `$ ）へと統合され、スピン・電子軌道・電子配置・電子雲のすべてを純粋な代数的必然として規定する。さらに、恒星内部の核融合から超新星爆発という極限フレームレート駆動を経て全元素が宇宙へ解放されることで、ビッグバン初期の水素残差は水（ $` K=0 `$ ）およびアミノ酸シード（ $` A_4`$ ）へと昇華し、宇宙の物質進化と生命基盤を結ぶ単一の因果律を形成する。
[whitepaper_en_jp_mathematical_model_of_periodic_element_structure_and_cosmological_circulation_based_on_orthogonal_projection_and_the_24_cell_f4.md](https://github.com/user-attachments/files/35592970/whitepaper_en_jp_mathematical_model_of_periodic_element_structure_and_cosmological_circulation_based_on_orthogonal_projection_and_the_24_cell_f4.md)

---

## License

This work is dedicated to the public domain under **CC0 1.0 Universal**.
