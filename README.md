# 原子はじき出し数（NRTモデル）— NIEL と $`E_d`$ から欠陥生成数を求める

> **公開サイト構成**: このリポジトリ／ページは解説用の `README.md` と `docs/images/` の図のみを公開します。ソースコード・PDF・データファイルは含みません。


本ページは、**NIEL（Non-Ionizing Energy Loss）** と **しきいはじき出しエネルギー $`E_d`$** を用いて、**NRT（Norgett–Robinson–Torrens）モデル**による欠陥（Frenkel pair / displacement）の生成数を求める方法を整理した図付き解説です。

主参照資料:

- [IAEA INDC(NDS)-0624](https://www-nds.iaea.org/publications/indc/indc-nds-0624.pdf) — IAEA INDC(NDS)-0624 *Primary Radiation Damage*（2012）
- [Liu et al., *Sensors* 2019](https://doi.org/10.3390/s19081767) — Liu et al., *Sensors* 2019, 19, 1767（Si SDD / Geant4・NIEL定義）
- [Chen & Chen, *Nucl. Mater. Energy* 2024](https://doi.org/10.1016/j.nme.2024.101800) — Chen & Chen, *Nuclear Materials and Energy* 41 (2024) 101800（near-threshold mARC-DPAの26材料検証）
- [Gutiérrez-Camacho et al., *Sci. Rep.* 2025](https://doi.org/10.1038/s41598-025-05661-2) — Gutiérrez-Camacho et al., *Scientific Reports* 15 (2025) 20596（BCA・MD・fer-arc-dpa統合）

数値例の比較対象材料は **Al / Fe / Cu / W / Si** です。

---

## 目的と前提

| 項目 | 内容 |
|------|------|
| 入力 | NIEL、フルエンス $`\Phi`$（またはスペクトル）、材料密度 $`\rho`$、$`E_d`$ |
| 出力 | NRT等価一次変位密度 $`n_{\mathrm{NRT}}`$ ($`\mathrm{cm^{-3}}`$)、総変位数、NRT-dpa、一次変位生成率 $`G_{\mathrm{NRT}}`$ |
| モデル | 標準 NRT（$`\kappa = 0.8`$）。arc-dpa は概念のみ紹介 |
| 単位規約 | NIEL: $`\mathrm{MeV cm^{2} g^{-1}}`$、$`\Phi`$: $`\mathrm{cm^{-2}}`$、$`E_d`$: eV |

**重要な前提**

- ここで用いる NIEL は、格子への**損傷エネルギー（damage energy）**に対応する非電離損失として定義された値であること。
- NRT の係数 **0.8** は BCA 由来の前方散乱補正であり、**カスケード後に生き残る欠陥の割合ではない**。
- NRT-dpa / NRT 欠陥数は、実験や MD で観測される生存 Frenkel pair 数そのものではない（相関指標として広く使われる）。

### 客観評価（2026年7月更新）

現行整理の中心である $`\mathrm{DDD}=\Phi \mathrm{NIEL}`$ と、損傷エネルギーからNRT変位数へ換算する考え方は、NRL/NASAのDDD法、IAEAのNRT-dpa資料、GriffinのSi damage response解説と整合します。一方、初版には次の修正が必要でした。

1. **NRT区分関数の線形域開始点**  
   初版の $`2E_d`$ では $`\nu`$ が1から0.8へ不連続になります。標準modified Kinchin–Pease/NRTは
   $`2E_d/\kappa=2.5E_d`$（$`\kappa=0.8`$）を境界とし、$`\nu=1`$に連続させます。
2. **0.8の記号**  
   初版の $`\eta`$ は、arc-dpa等で使うエネルギー依存の欠陥生成効率と混同します。本資料ではNRTの原子散乱補正を $`\kappa=0.8`$ と表します。
3. **「欠陥密度」の意味**  
   式から得る量は、NRTが予測する**一次変位の等価密度（source term）**です。照射後に残る空孔・格子間原子・電気的に活性な欠陥の実濃度ではありません。
4. **「生成率」の欠落**  
   フルエンスでは累積量、フラックスでは時間あたり生成率を求めます。生成率式を下に追加しました。
5. **NIELと$`E_d`$の整合**  
   NIEL値自体が採用したしきい値、Lindhard分配、反応モデルに依存する場合があります。NIEL表と後段の$`E_d`$は同じ規約を使うべきで、NIELを固定したまま$`E_d`$だけ変える感度図は「条件付きの代数感度」です。

### 最近の研究による補足

#### Chen & Chen (2024): near-threshold mARC-DPA

MeV電子照射では、反跳エネルギーがしきい値付近に集中するため、平均しきい値 $`E_d`$ だけを用いたNRTのstep関数が粗い近似になります。同論文は26材料の低温電子照射データとmARC-DPAを比較し、次を示しています。

- 結晶方位ごとのしきい値分布を、**最小しきい値 $`E_{d,\min}`$** と平均しきい値 $`E_d`$ に分ける必要がある。
- mARC/fer-arc型モデルでは $`E_{d,\min}<T_d<2E_d/\kappa`$ を一律に1とせず、損傷エネルギーに応じて滑らかに増加させる。
- NRT断面積は、低い電子エネルギーでは実験を過小評価し、高い反跳エネルギー側では過大評価へ移る場合がある（同論文 Fig. 9, §5.2）。
- 電気抵抗変化から求めた実験断面積は、Frenkel pair当たり抵抗変化 $`\rho_{\mathrm{FP}}`$ に依存する。比較で拘束されるのは個々の値ではなく $`\rho_{\mathrm{FP}}/E_d`$ の組合せである場合がある。

同論文の検証値の例は、最小しきい値が Al 16 eV、Cu 17 eV、Fe 17 eV、W 40 eVです（Table 3）。一方、平均しきい値には本資料と同じ Al 27、Cu 30、Fe 40、W 90 eVを用いています（Table 2）。最小値を平均 $`E_d`$ の代わりに連続NRT換算へ入れていけません。

#### Gutiérrez-Camacho et al. (2025): BCA + MD + fer-arc-dpa

この研究はSRIMのPKA位置・エネルギー、CascadesDBのMD cascade debris、低エネルギー残差にfer-arc-dpaを組み合わせ、Fe/Wへの1・5 MeV自己イオン照射を再構成しています。

- 標準NRT式の中間域を $`E_d\le T_{\mathrm{dam}}\le2E_d/\kappa`$、線形域を $`T_{\mathrm{dam}}>2E_d/\kappa`$ と明記しており、本資料の修正式と一致する（Eq. 1）。
- **PKA運動エネルギー $`E_{\mathrm{PKA}}`$ と損傷エネルギー $`T_{\mathrm{dam}}`$ は別物**であり、電子阻止損失を除く必要がある。
- Lindhard–Robinson式だけでなくSRIM由来変換も比較し、Feでは差が目立つ一方、Wでは近い結果となった（Fig. 1, Eqs. 10–11）。したがって $`E_{\mathrm{PKA}}\to T_{\mathrm{dam}}`$ 変換も不確かさの源になる。
- FeのMD debrisに基づく変位効率は条件によりNRTの約40–45%で、fer-arc-dpaに近い。Wでは50 keV超でMDとfer-arc-dpaの差が大きく、大きな欠陥クラスターが再結合やsubcascade分裂を変える可能性が示された。
- 同じdpaでも空孔・格子間原子の位置とクラスターサイズ分布は一意に定まらない。kMCやcluster dynamicsへ接続するには、スカラーのNIEL/DDD/dpaだけでは情報が不足する。

同論文は $`\kappa=0.8`$ を “displacement efficiency” と呼びますが、これはNRT式内部の固定係数です。arc-dpaのエネルギー依存効率 $`\xi_{\mathrm{arc}}(T_d)`$ や、MD debris/NRT比（Feで約0.4）とは別物です。本資料では混同を避けるため $`\kappa`$ を「NRT原子散乱補正」、$`\xi`$ を「カスケード後の欠陥生成・生存補正」と呼び分けます。

これらの最近の研究は、本資料の出力を「実欠陥分布」ではなく**標準NRTによる一次損傷source term**と位置づける根拠を強めます。本公開資料はmARC/fer-arc-dpa、MD debris、クラスター分布の計算手順までは扱いません。

#### Sensors (2019) の結果を最近の研究から読み直す

Sensors論文はGeant4でSi中のPKA、非電離沈着、off-site atom / vacancy数を評価していますが、そこで示す欠陥数はMDで直接得た残存欠陥ではなく、Robinson–NRT型の関係式（Eqs. 6–8）によるモデル推定です。特にEq. 8は輸送step前後の損傷エネルギー差を用い、PKAが生成する二次粒子を考慮しない条件を明記しています。

同論文では、NIELの厚さ依存評価（Figs. 12–13）とNRTステップごとのoff-site atom計数は別の解析です。本READMEの $`\Phi\times\mathrm{NIEL}\to\mathrm{DDD}\to n_{\mathrm{NRT}}`$ を同論文が直接実行・検証したわけではありません。

したがって、同論文から支持されるのは「中性子エネルギー・PKAスペクトル・NIEL・NRT推定変位数の関係」であり、次の量を直接与えるものではありません。

- カスケード緩和後に生存するFrenkel pair濃度
- 空孔・格子間原子のクラスターサイズ分布
- アニーリング後の電気的活性欠陥濃度

2024/2025年研究を踏まえると、Siでもしきい値近傍では方位依存のTDE分布、高エネルギーではカスケード再結合・クラスター化を別途検討する必要があります。

---

## 計算の流れ

```mermaid
flowchart LR
    A["入射粒子フルエンス Φ"] --> C["DDD = Φ × NIEL"]
    B["NIEL"] --> C
    C --> D["nNRT = DDD × ρ × κ / (2 Ed)"]
    E["ρ, Ed"] --> D
    D --> F["n, N = nV, dpa = n/Natoms"]
```

![計算フロー](docs/images/fig04_calculation_flow.png)

**解説**: 単色照射では NIEL とフルエンスの積が質量あたり損傷エネルギー（DDD）になる。NRT 連続近似では、このエネルギーを $`2E_d`$ で割って変位数に換算し、係数 $`\kappa=0.8`$ を掛ける。材料密度 $`\rho`$ を掛けることで体積あたりのNRT等価一次変位密度になる。

---

## 用語と単位

| 記号 | 意味 | 典型単位 |
|------|------|----------|
| NIEL | Non-Ionizing Energy Loss（核沈着・損傷エネルギー寄与） | $`\mathrm{MeV cm^{2} g^{-1}}`$ |
| DDD | Displacement Damage Dose（= $`\Phi \times`$ NIEL） | $`\mathrm{MeV g^{-1}}`$ |
| $`T_d`$, $`T_{\mathrm{dam}}`$ | PKA の損傷エネルギー（電子阻止を除いた格子寄与） | eV |
| $`E_d`$ | しきいはじき出しエネルギー（平均） | eV |
| $`\nu_{\mathrm{NRT}}`$ | 1 PKA あたりの NRT 予測変位数 | 無次元 |
| $`n_{\mathrm{NRT}}`$ | NRT等価一次変位密度（累積source term） | $`\mathrm{cm^{-3}}`$ |
| $`G_{\mathrm{NRT}}`$ | NRT一次変位生成率（除去過程を含まない） | $`\mathrm{cm^{-3} s^{-1}}`$ |
| dpa | displacements per atom | 無次元 |
| $`\kappa`$ | NRT原子散乱補正（標準値 0.8） | 無次元 |

IAEA INDC(NDS)-0624 では、文脈によって **NIELを核沈着の損傷エネルギー $`F_{D,n}`$** と対応づけています（Nordlund 節）。ただしNIELは「核反応で失われた全エネルギー」と同義ではなく、通常は反跳エネルギーのうち電子励起・電離へ流れる分をLindhard型分配で除いた、原子運動への寄与です。Sensors 論文のEq. 2は、記号の意味を明確化すると


```math
\mathrm{NIEL}(T)=\frac{E_{\mathrm{nonion}}}{\rho x}
=\frac{TQ(T)}{\rho x}
```


と読めます。ここで $`E_{\mathrm{nonion}}`$ は標的厚さ $`x`$ 内に沈着した非電離エネルギーであり、本資料のしきい値 $`E_d`$ とは別物です（原論文は両者に似た記号を使っており紛らわしいため、本資料では分離しました）。同式の別表現は変位損傷断面積 $`\sigma_d`$ を含むため、別途NRT変位断面積として与えられた量へ再び $`\kappa/(2E_d)`$ を掛けてはいけません。**使用するNIELが損傷エネルギー型か、変位断面積から構成された量かをデータ提供元で確認すること**が必須です。

---

## NRT 理論

### 1. PKA 損傷エネルギーに対する区分関数

標準 NRT（Kinchin–Pease → Norgett–Robinson–Torrens）:


```math
\nu_{\mathrm{NRT}}(T_d)=
\begin{cases}
0 & T_d < E_d \\
1 & E_d \le T_d < \dfrac{2E_d}{\kappa} \\
\dfrac{\kappa T_d}{2E_d} & T_d \ge \dfrac{2E_d}{\kappa}
\end{cases},
\qquad \kappa=0.8
```


![NRT区分関数](docs/images/fig01_nrt_piecewise.png)

**解説**

- $`T_d < E_d`$: はじき出しが起きない → $`\nu=0`$
- $`E_d \le T_d < 2E_d/\kappa=2.5E_d`$: 1 個のNRT変位 → $`\nu=1`$
- $`T_d \ge 2E_d/\kappa`$: 線形領域。係数 $`\kappa=0.8`$ は現実的な原子散乱を表すBCA由来の補正

出典: INDC(NDS)-0624, Stoller（p.12–13）、Nordlund（p.19–20）。

### 2. NIEL からの連続近似（本リポジトリの主計算）

高エネルギー側の線形領域に対応し、質量あたり損傷エネルギー DDD からNRT等価一次変位密度を求める:


```math
\mathrm{DDD}=\Phi\cdot\mathrm{NIEL}
```


```math
n_{\mathrm{NRT}}=\frac{\mathrm{DDD} \rho \kappa}{2E_d^{\mathrm{(MeV)}}},\qquad
E_d^{\mathrm{(MeV)}}=E_d^{\mathrm{(eV)}}\times 10^{-6},\qquad
\kappa=0.8
```


単色照射ではまとめて


```math
n_{\mathrm{NRT}}=\Phi\cdot\mathrm{NIEL}\cdot\frac{\rho \kappa}{2E_d^{\mathrm{(MeV)}}}
```


スペクトル照射では


```math
n_{\mathrm{NRT}}=\left(\int \mathrm{NIEL}(E)\frac{d\Phi}{dE}dE\right)\frac{\rho \kappa}{2E_d^{\mathrm{(MeV)}}}
```


さらに


```math
N_{\mathrm{NRT}}=n_{\mathrm{NRT}} V,\qquad
\mathrm{NRT\text{-}dpa}=\frac{n_{\mathrm{NRT}}}{N_{\mathrm{atoms}}},\qquad
N_{\mathrm{atoms}}=\frac{\rho N_A}{M}
```


Sensors 論文（Eq. 6）の $`2.5E_d`$ と $`0.4E_D/E_d`$ は、
$`2E_d/\kappa`$ と $`\kappa E_D/(2E_d)`$（$`\kappa=0.8`$）に対応します。したがって、これは標準modified Kinchin–Pease/NRTの連続な区分表現と整合します。

### 3. 放射線照射欠陥の生成率

フルエンス $`\Phi`$ ($`\mathrm{cm^{-2}}`$) は時間積分量、フラックス $`\dot{\Phi}`$ ($`\mathrm{cm^{-2} s^{-1}}`$) は時間あたりの量です。単色場では


```math
\dot{\mathrm{DDD}}=\dot{\Phi} \mathrm{NIEL}
\quad [\mathrm{MeV g^{-1} s^{-1}}]
```


```math
G_{\mathrm{NRT}}=
\frac{\dot{\mathrm{DDD}}\rho \kappa}{2E_d^{\mathrm{(MeV)}}}
=\dot{\Phi} \mathrm{NIEL}
\frac{\rho \kappa}{2E_d^{\mathrm{(MeV)}}}
\quad [\mathrm{cm^{-3} s^{-1}}]
```


エネルギースペクトルを持つ場では


```math
G_{\mathrm{NRT}}=
\left(\int \mathrm{NIEL}(E)
\frac{d\dot{\Phi}}{dE}dE\right)
\frac{\rho \kappa}{2E_d^{\mathrm{(MeV)}}}.
```


対応するNRT-dpa率は


```math
\dot{d}_{\mathrm{NRT}}=
\frac{G_{\mathrm{NRT}}}{N_{\mathrm{atoms}}}
\quad [\mathrm{s^{-1}}]
```


です。

フラックスとNIELが一定で、再結合・アニーリング等を無視すれば
$`n_{\mathrm{NRT}}(t)=G_{\mathrm{NRT}}t`$ です。しかし観測される欠陥濃度 $`C`$ は一般に


```math
\frac{dC}{dt}=G_{\mathrm{NRT}}-R(C,T,\ldots)
```


であり、$`R`$ はカスケード内再結合、欠陥間再結合、クラスター化、表面・シンクへの消失、熱・光アニーリング等を表します。したがって $`G_{\mathrm{NRT}}`$ は**一次損傷のsource term**であり、正味の欠陥濃度増加率ではありません。

### 4. 低エネルギーPKAを含む場合の区分関数積分

上記のNIEL経路は、集約された損傷エネルギーへ高エネルギー線形式を適用する換算です。低エネルギーPKAが多い場合、集約後のDDDだけからは $`T_d<E_d`$ のゼロ領域と $`E_d\le T_d<2E_d/\kappa`$ のplateauを復元できません。

PKA損傷エネルギー別の事象生成率 $`dR_{\mathrm{PKA}}/dT_d`$ が得られる場合は、次を用います。


```math
G_{\mathrm{NRT}}=
\int \nu_{\mathrm{NRT}}(T_d)
\frac{dR_{\mathrm{PKA}}}{dT_d}dT_d
```


ここで $`T_d`$ は生のPKA運動エネルギーではなく、Lindhard–Robinson分配後の**損傷エネルギー**です。この積分により、しきい値近傍のゼロ領域と plateau を反映できます。しきい値近傍の電子・γ線反跳や低エネルギーPKAが支配的な場では、単一の平均 $`E_d`$ 自体も近似となるため、方位別しきい値やより詳細なモデルが必要です。

---

## 材料パラメータ

比較計算に用いる材料パラメータは次のとおりです（NRT平均しきい値を採用）。

| 材料 | $`\rho`$ ($`\mathrm{g cm^{-3}}`$) | $`M`$ ($`\mathrm{g mol^{-1}}`$) | $`E_d`$ (eV) | 出典・注記 |
|------|--------------------------|------------------------|--------------|------------|
| Al | 2.70 | 26.9815 | **27** | NRT平均TDE。2024 mARCの最小TDEは16 eV |
| Fe | 7.87 | 55.845 | **40** | NRT平均TDE。最小TDEは2024年17 eV、2025年20 eV |
| Cu | 8.96 | 63.546 | **30** | NRT平均TDE。2024 mARCの最小TDEは約17 eV |
| W | 19.25 | 183.84 | **90** | NRT/ASTM系平均TDE。2024年の最小TDEは40 eV。2025 arc-dpa/MDセットは平均70・最小42 eV |
| Si | 2.329 | 28.0855 | **20.5** | 比較用推奨値（文献では 15–25 eV 程度の幅あり。ASTM E722 系では歴史的に 25 eV も使用） |

![材料比較](docs/images/fig02_material_comparison.png)

**解説**: 同じ DDD でも、$`n_{\mathrm{NRT}} \propto \rho / E_d`$ のため材料ごとにNRT等価一次変位密度が異なります。密度が高く $`E_d`$ が小さいほど、同じ損傷エネルギーあたりのNRT予測変位数は大きくなります。この図は**同じDDDを各材料へ与えた場合の換算比較**であり、同じ入射粒子・エネルギーで各材料のNIELが同じという意味ではありません。

> $`E_{d,\min}`$ と平均 $`E_d`$ は別の物理量です。標準NRT連続換算には平均 $`E_d`$ を用い、mARC/fer-arc-dpaでは両方をモデル固有パラメータとして用います。Wの70 eVと90 eVのようにモデル間で採用値が異なる場合、効率関数を含むパラメータセット全体を揃え、一部だけを混用しないでください。

---

## 数値例（手計算）

### 例1: Si、単色照射

条件:

- NIEL = $`0.01 \mathrm{MeV cm^{2} g^{-1}}`$
- $`\Phi = 1\times 10^{14} \mathrm{cm^{-2}}`$
- $`\rho = 2.329 \mathrm{g cm^{-3}}`$
- $`E_d = 20.5`$ eV = $`2.05\times 10^{-5}`$ MeV
- $`\kappa = 0.8`$


```math
n
=\frac{(1\times 10^{14})(0.01)(2.329)(0.8)}{2\times 2.05\times 10^{-5}}
\approx 4.54\times 10^{16}\ \mathrm{cm^{-3}}
```


体積 $`V=0.1 \mathrm{cm^{3}}`$ なら総欠陥数 $`N=nV\approx 4.54\times 10^{15}`$。

原子数密度 $`N_{\mathrm{atoms}}=\rho N_A/M \approx 5.00\times 10^{22} \mathrm{cm^{-3}}`$ より


```math
\mathrm{dpa}=n/N_{\mathrm{atoms}}\approx 9.1\times 10^{-7}
```


### 例2: 同一 DDD での材料比較

DDD = $`1\times 10^{12} \mathrm{MeV g^{-1}}`$（例: NIEL=0.01、$`\Phi=1\times 10^{14}`$）のとき、

```math
n_{\mathrm{NRT}}=\mathrm{DDD} \rho \kappa/(2E_d)
```

は概ね次の順になります（$`E_d`$ と $`\rho`$ の組み合わせによる）:

| 材料 | n の相対傾向 |
|------|------------------|
| Al | ρ 中程度・Ed=27 → 中〜大 |
| Fe | ρ 大・Ed=40 → 大 |
| Cu | ρ 大・Ed=30 → 大 |
| W | ρ 最大・Ed=90 → 中 |
| Si | ρ 小・Ed=20.5 → 中 |

正確な値は上式 $`n_{\mathrm{NRT}}=\mathrm{DDD} \rho \kappa/(2E_d)`$ で計算できます。

### 例3: Si の感度

![Si感度](docs/images/fig03_si_sensitivity.png)

**解説**

- (a) NIEL に比例して $`n_{\mathrm{NRT}}`$ が増える
- (b) フルエンスに比例して $`n_{\mathrm{NRT}}`$ が増える
- (c) $`E_d`$ が大きいほど $`n_{\mathrm{NRT}}`$ は小さくなる（条件付きで $`n_{\mathrm{NRT}} \propto 1/E_d`$）

Si の $`E_d`$ は文献・規格で幅があるため、比較研究では採用値を明示することが重要です。図(c)はNIELを固定して$`E_d`$だけを変えた**条件付き感度**です。実際のNIEL表も$`E_d`$やしきい値処理に依存し得るため、物理的な再計算ではNIEL側も同じ条件で更新してください。

---

## 例4: SR-NIEL（Si）による具体計算

SR-NIEL Web計算機の Si 結果 PDF（proton / electron）から抽出した NIEL 表を用い、本リポジトリの NRT 換算で欠陥導入量を計算します。

- NIEL データ: SR-NIEL Web計算機の Si（proton / electron）結果
- Si パラメータ: $`\rho=2.329 \mathrm{g cm^{-3}}`$, $`E_d=20.5 \mathrm{eV}`$, $`\kappa=0.8`$
- 参考実装・可視化: [shirokawakita/sr_niel_analysis](https://github.com/shirokawakita/sr_niel_analysis)

> 注意: [sr_niel_analysis](https://github.com/shirokawakita/sr_niel_analysis) の既定例は $`E_d=25 \mathrm{eV}`$、$`\rho=2.33 \mathrm{g cm^{-3}}`$ です。本リポジトリは平均しきい値 $`E_d=20.5 \mathrm{eV}`$ を使うため、数値は一致しません。また同リポジトリの「欠陥生成率 ($`\mathrm{cm^{-1}}`$)」は $`n_{\mathrm{NRT}}/\Phi`$ であり、本資料のフラックス基準 $`G_{\mathrm{NRT}}`$ ($`\mathrm{cm^{-3} s^{-1}}`$) とは単位が異なります。

![SR-NIEL Si](docs/images/fig05_sr_niel_si.png)

**図の読み方**: 同じエネルギーでも proton の NIEL は electron より桁違いに大きい。電子はしきい値近傍から緩やかに立ち上がり、高エネルギー側でほぼ平坦に近づく。

![SR-NIEL NRT](docs/images/fig06_sr_niel_si_nrt.png)

左: $`\Phi=10^{14} \mathrm{cm^{-2}}`$ での $`n_{\mathrm{NRT}}`$。右: $`\dot{\Phi}=10^{10} \mathrm{cm^{-2} s^{-1}}`$ での $`G_{\mathrm{NRT}}`$。いずれも NIEL に比例するため、曲線形状は NIEL と同じです。

### 代表点の数値（手計算確認用）

条件: $`\Phi = 1 \times 10^{14}\ \mathrm{cm^{-2}}`$、
$`\dot{\Phi} = 1 \times 10^{10}\ \mathrm{cm^{-2} s^{-1}}`$、
$`E_d = 20.5\ \mathrm{eV}`$、$`\kappa = 0.8`$。

| 粒子 | $`E`$ (MeV) | NIEL ($`\mathrm{MeV cm^{2} g^{-1}}`$) | $`n_{\mathrm{NRT}}`$ ($`\mathrm{cm^{-3}}`$) | $`G_{\mathrm{NRT}}`$ ($`\mathrm{cm^{-3} s^{-1}}`$) | NRT-dpa |
|------|-----------|--------------------------------------|------------------------------------------|--------------------------------------------------|---------|
| proton | 1 | $`6.344 \times 10^{-2}`$ | $`2.88 \times 10^{17}`$ | $`2.88 \times 10^{13}`$ | $`5.77 \times 10^{-6}`$ |
| proton | 10 | $`9.404 \times 10^{-3}`$ | $`4.27 \times 10^{16}`$ | $`4.27 \times 10^{12}`$ | $`8.56 \times 10^{-7}`$ |
| proton | 100 | $`2.976 \times 10^{-3}`$ | $`1.35 \times 10^{16}`$ | $`1.35 \times 10^{12}`$ | $`2.71 \times 10^{-7}`$ |
| electron | 1 | $`2.798 \times 10^{-5}`$ | $`1.27 \times 10^{14}`$ | $`1.27 \times 10^{10}`$ | $`2.55 \times 10^{-9}`$ |
| electron | 10 | $`9.058 \times 10^{-5}`$ | $`4.12 \times 10^{14}`$ | $`4.12 \times 10^{10}`$ | $`8.24 \times 10^{-9}`$ |
| electron | 100 | $`1.322 \times 10^{-4}`$ | $`6.01 \times 10^{14}`$ | $`6.01 \times 10^{10}`$ | $`1.20 \times 10^{-8}`$ |

1 MeV 陽子の検算:

```math
n_{\mathrm{NRT}}
=\Phi\cdot\mathrm{NIEL}\cdot\frac{\rho\kappa}{2E_d^{\mathrm{(MeV)}}}
=(1\times 10^{14})(6.3442\times 10^{-2})
\frac{(2.329)(0.8)}{2\times 2.05\times 10^{-5}}
\approx 2.88\times 10^{17}\ \mathrm{cm^{-3}}
```

同じ条件でのフルエンス正規化量（sr_niel_analysis と同型）は

```math
\frac{n_{\mathrm{NRT}}}{\Phi}
\approx 2.88\times 10^{3}\ \mathrm{cm^{-1}}.
```

1 MeV 電子では NIEL が約 $`2.8\times 10^{-5}`$ のため、$`n_{\mathrm{NRT}}`$ は陽子の約 $`1/2300`$ です。同じフルエンスでも粒子種・エネルギーで欠陥導入量が大きく変わることを示します。

![SR-NIEL examples](docs/images/fig07_sr_niel_si_examples.png)

詳細なエネルギー依存は、開発用リポジトリ側の計算スクリプトで再生成できます。

---

## 適用条件と注意事項

1. **NRT ≠ 生存欠陥数**  
   MD では高エネルギーカスケードで安定欠陥が NRT 予測の **約 30%** 程度になる例が報告されています（INDC-0624 Stoller; Pechenkin では有効 dpa ≈ NRT-dpa の 1/3）。

2. **arc-dpa**  
   Nordlund らは効率関数 $`\xi(E)`$ で $`N=\xi N_{\mathrm{NRT}}`$ とする arc-dpa を提案しています。金属の核衝突領域向けで、半導体・イオン結晶にはそのまま適用できません。また、Feでは高エネルギーで効率が約0.3へ飽和する近似が有効ですが、WではMDで調べられた範囲内に同じ飽和が現れず、fer-arc-dpaとの差が残ります（Gutiérrez-Camacho et al. 2025）。本公開資料の数値例・図は標準 NRT のみを対象とします（混同防止）。

3. **化合物・セラミックス**  
   単純な単一 $`E_d`$ の NRT-dpa は不適切な場合があります（INDC-0624 Crocombette 等）。

4. **半導体**  
   変位損傷に加え電離損傷が支配的な場合があり、NIEL/dpa だけではデバイス劣化を説明しきれないことがあります（Sensors 論文の γ 線例では変位損傷は中性子に比べ無視できる、と報告）。

5. **$`E_d`$ の方位依存・文献差**  
   結晶方位で閾値が変わり、文献・規格でも値が異なります。比較時は採用値を明記してください。

6. **NIEL の定義**  
   閾値未満の sub-threshold recoil を含む体積積分 NIEL をそのまま NRT 式に入れると過大評価し得る、との指摘があります（Nordlund, INDC-0624 p.19）。

7. **DDDは実欠陥数そのものではない**  
   半導体分野のDDD法は、異なる粒子・エネルギーによるデバイス劣化を共通軸で相関づける一次近似です。電気特性の劣化は欠陥種、クラスター、注入率、温度、アニーリング、デバイス構造にも依存します。

8. **フラックス依存性**  
   除去過程が無視できれば、同じ総フルエンスに対する累積NRT量はフラックスによらず同じです。しかし、照射中のアニーリングや欠陥反応が競合すれば、観測される欠陥濃度・性能劣化はフラックス依存になり得ます。

---

## ディレクトリ構成（公開内容）

```text
.
├── README.md
└── docs/
    └── images/
        ├── fig01_nrt_piecewise.png
        ├── fig02_material_comparison.png
        ├── fig03_si_sensitivity.png
        ├── fig04_calculation_flow.png
        ├── fig05_sr_niel_si.png
        ├── fig06_sr_niel_si_nrt.png
        └── fig07_sr_niel_si_examples.png
```

| 図 | 内容 |
|----|------|
| `fig01_nrt_piecewise.png` | NRT 区分関数 |
| `fig02_material_comparison.png` | Al/Fe/Cu/W/Si の DDD–$`n`$ 比較 |
| `fig03_si_sensitivity.png` | Si の NIEL / $`\Phi`$ / $`E_d`$ 感度 |
| `fig04_calculation_flow.png` | 計算フロー |
| `fig05_sr_niel_si.png` | SR-NIEL Si（proton / electron） |
| `fig06_sr_niel_si_nrt.png` | SR-NIEL からの $`n_{\mathrm{NRT}}`$ / $`G_{\mathrm{NRT}}`$ |
| `fig07_sr_niel_si_examples.png` | 代表エネルギーでの数値例 |

---

## 参照

1. Norgett, M. J.; Robinson, M. T.; Torrens, I. M. *Nucl. Eng. Des.* **1975** — NRT 原論文  
2. Kinchin, G. H.; Pease, R. S. *Rep. Prog. Phys.* **1955** — KP 式  
3. [IAEA INDC(NDS)-0624（2012）](https://www-nds.iaea.org/publications/indc/indc-nds-0624.pdf)  
   - Stoller: dose units / NRT 式  
   - Nordlund: NIEL と modified NRT / arc-dpa  
   - Konobeyev: displacement cross sections / $`E_d`$ 例  
   - Fukahori: PKA / KERMA / DPA、Lindhard–Robinson 分配  
4. [Liu et al., “Simulation of Radiation Damage for Silicon Drift Detector,” *Sensors* **2019**, 19, 1767](https://doi.org/10.3390/s19081767)（NIEL定義、Si SDD、Geant4）  
5. Robinson, M. T.; Torrens, I. M. *Phys. Rev. B* **1974**, 9, 5008 — BCA（Sensors Eq. 6 の参照）  
6. [Griffin, P. J., SAND2016-2269](https://doi.org/10.2172/1561023) — Si damage response / $`E_d`$ 推奨の議論  
7. ASTM E722 / E521 / E693 — Si・Fe の損傷指標・推奨 $`E_d`$ の規格文脈  
8. [Messenger, S. R. et al., NASA/NRL displacement damage dose methodology](https://ntrs.nasa.gov/citations/20090022289) — DDD法と太陽電池劣化相関  
9. [Iwamoto, Y. et al., “Development of a method for calculating effective displacement damage doses in semiconductors and applications to space field,” *PLOS ONE* **17** (2022), e0276364](https://doi.org/10.1371/journal.pone.0276364) — conventional DDDとMDに基づくeffective DDD  
10. [IAEA Primary Radiation Damage Cross Sections CRP F44003](https://www.iaea.org/projects/crp/f44003) — NRT-dpaの限界と更新指標  
11. [Nordlund, K. et al., “Improving atomic displacement and replacement calculations with physically realistic damage models,” *Nature Communications* **9** (2018), 1084](https://doi.org/10.1038/s41467-018-03415-5) — $`2E_d/0.8`$ を含むNRT区分式とarc-dpa  
12. [Chen, S. & Chen, S., “Systematic study of displacement threshold and the near-threshold primary radiation damage model,” *Nuclear Materials and Energy* **41** (2024), 101800](https://doi.org/10.1016/j.nme.2024.101800)（26材料のmARC-DPA検証、$`E_{d,\min}`$）  
13. [Gutiérrez-Camacho, A.-C., Caturla, M. J. & Sand, A. E., “Towards a standardised methodology of radiation damage defect distributions for microstructure evolution models,” *Scientific Reports* **15** (2025), 20596](https://doi.org/10.1038/s41598-025-05661-2)（SRIM+BCA、CascadesDB、fer-arc-dpa）  
14. [SR-NIEL](http://www.sr-niel.org/) — Screened Relativistic NIEL Web calculator（本資料の Si NIEL 表の取得元）  
15. [shirokawakita/sr_niel_analysis](https://github.com/shirokawakita/sr_niel_analysis) — SR-NIEL PDF 抽出・可視化・欠陥換算の参考実装  

---

## まとめ

1. **NIEL × フルエンス** で損傷エネルギー線量（DDD）を得る  
2. **$`n_{\mathrm{NRT}} = \mathrm{DDD} \rho \kappa/(2E_d)`$**（$`\kappa=0.8`$）でNRT等価一次変位密度を得る
3. 必要に応じて **総数 $`N=nV`$** と **dpa = $`n/N_{\mathrm{atoms}}`$** に換算する  
4. フラックスを使えば **$`G_{\mathrm{NRT}}=\dot{\Phi} \mathrm{NIEL}\rho \kappa/(2E_d)`$** として一次変位生成率を得る  
5. 結果は **NRT一次損傷のsource term**であり、生存欠陥数・正味生成率・デバイス劣化そのものではない  

上記の単位規約と式が、本公開資料の数値例・図の根拠です。
