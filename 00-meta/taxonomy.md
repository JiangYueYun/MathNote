# 分类法

目录树以仓库根目录的 [README.md](../README.md) 为准。本文件只规定一条公式该落在哪里。

## 三级

1. **分支**是 `01` 到 `09` 这些目录，用来走路。
2. **主题**是分支下的目录。id 前缀按主题固定，见 [writing-style.md](writing-style.md)。
3. **文件**是主题里的一篇稿。一个文件只服务一个检索意图。线性代数的切分是样板。

主题目录已经建好。公式文件在第一条公式写入时再建。

## 唯一归宿

一条命题只有一个源文件。

- 条件不同，才是另一条 id。例如 Riemann 积分与 Lebesgue 积分。
- 只换了等价符号，不是另一条。在备注里翻译。
- `90`–`99` 是视图，只放结论和链接，不放条件和证明。
- `09-applied` 写应用形态：多出来的假设、工程记号、对源 id 的回链。纯数学陈述已经在 `01`–`08` 有归宿时，不在这里再写一遍。
- 没有纯数学对应物的命题，源可以在 `09-applied`。针孔相机、排队稳态属于这一类。

`00-meta` 不放公式。

## MSC 只作取向

文件夹注释里的 MSC 用来对照，不是收录边界。和 MSC 不一致、而且是有意的，有这些：

| 目录 | 取向 | 本库的决定 |
| --- | --- | --- |
| 01-foundations | 03，外加 18 | 范畴论按 MSC 在 18。放在基础，避免代数分支过宽 |
| 02-algebra | 12–13、15–20 | 代数几何（14）在几何拓扑分支 |
| 04-analysis | 26–49 | 含特殊函数（33）与积分变换（44） |
| 05-geometry-topology | 51–58，以及 14 | 代数几何在这里 |
| 06-discrete | 05–06，以及编码 | 密码只收能写成恒等式的内容 |
| 07-probability-statistics | 60–62，以及 94 | 信息论放在概率旁边 |
| 08-numerical-optimization | 65，以及优化 | 整数规划放在 linear-programming 主题里，不另开分支 |
| 09-applied | 70–94 的用法 | 不是这些分类号的第二份源 |

## 相对草图补上的源主题

- `04-analysis/special-functions`。特殊函数若只出现在 `90-tables`，视图就变成了源，和「表里不写推导、不充当定义」冲突。
- `04-analysis/vector-calculus`。$\mathbb{R}^n$ 上的梯度、散度、经典 Stokes 既不是极限论，也不是流形上的外微分。

还没有单列、出现第一条公式再开目录的：渐近分析、动力系统。在那之前，渐近记号用 notation.md，离散动力系统先不要塞进 ode。

## 判定表

| 手头的内容 | 放到 | 不要放到 |
| --- | --- | --- |
| 量词、证明形式 | logic | 各分支里再写一套逻辑 |
| 集合存在、基数、选择公理 | set-theory | logic |
| 范畴极限、函子、自然变换 | category-theory | 不要按 MSC 18 改挂到代数 |
| 具体群或环的极限，陈述依赖该结构 | 该代数主题 | 不要只因为用了极限一词放进范畴 |
| 数系的构造与序 | number-systems | 算术基本定理放初等数论 |
| 因式、韦达、部分分式、AM-GM、三角恒等式 | elementary-algebra | 几何证明放欧氏几何；范数不等式放线性代数 |
| 矩阵、谱、范数不等式、矩阵求导恒等式 | linear-algebra | 圆锥曲线的几何放解析几何 |
| 群、环、域、Sylow、同态定理 | abstract-algebra | 理想与局部化放交换代数；域扩张放 Galois |
| 理想、局部化、诺特环 | commutative-algebra | 簇与概形放代数几何 |
| 域扩张、Galois、尺规作图 | galois-theory | 有限域上的码放编码 |
| 特征标、不可约表示、Schur | representation-theory | abstract-algebra |
| 同余、CRT、二次剩余、欧拉函数 | number-theory/elementary | ζ 与素数定理放解析数论 |
| ζ、素数定理、Dirichlet 级数 | number-theory/analytic | 不要在特殊函数里再写一份源 |
| 代数整数、类群、p-adic | number-theory/algebraic | 初等算术 |
| 极限、连续、导数、Riemann 积分、一致收敛 | real-analysis | Lebesgue 放测度；向量分析放 vector-calculus |
| Hölder、积分形式的 Jensen | real-analysis | 进入 $L^p$ 后改记 measure-theory，并回链 |
| 测度、Lebesgue、收敛定理 | measure-theory | 用概率语言写的几乎必然、条件期望放概率论 |
| 全纯、Cauchy、留数、Laurent | complex-analysis | 部分分式本身的代数恒等式放初等代数 |
| Banach、Hilbert、算子谱 | functional-analysis | 矩阵特征值放线性代数 |
| Fourier、Laplace、z 变换的定义和定理，卷积 | harmonic-analysis | 采样、滤波器、传递函数的系统读法放 signal-systems |
| Γ、Bessel、正交多项式、超几何 | special-functions | 90-tables 只留链接 |
| $\mathbb{R}^n$ 的梯度、散度、旋度、经典 Stokes、散度定理 | vector-calculus | 微分形式放微分几何；Green 函数放 PDE |
| 流形、度量、联络、曲率、外微分 | differential-geometry | 经典向量分析 |
| 常微分方程、稳定性、Sturm-Liouville | ode | 能控能观放控制；数值解法放数值分析 |
| 偏微分方程、Green 函数、弱形式 | pde | 向量分析恒等式放 vector-calculus |
| 三角形、圆、相似 | euclidean-geometry | 圆锥曲线放解析几何 |
| 圆锥曲线、二次曲面 | analytic-geometry | 二次型的代数放线性代数 |
| 簇、概形 | algebraic-geometry | 交换代数工具本身放交换代数 |
| 开闭、紧、连通、商空间 | point-set-topology | 基本群与同调放代数拓扑 |
| 基本群、同调、同伦 | algebraic-topology | 点集拓扑 |
| 计数、容斥、普通与指数生成函数、Pólya | combinatorics | 概率生成函数放概率；Dirichlet 级数放解析数论；z 变换放调和分析 |
| 连通、匹配、着色、图谱、最大流最小割 | graph-theory | 排队网络放运筹 |
| 偏序、格、布尔代数 | order-lattice | 逻辑形式系统放 logic |
| 码的界、重量、RSA/ECC 能写成的恒等式 | coding-crypto | 有限域理论放 Galois；协议步骤不写 |
| 概率空间、条件期望、极限定理、Markov 与 Chebyshev 不等式 | probability-theory | 马尔可夫链放随机过程 |
| 马尔可夫过程、布朗运动、鞅 | stochastic-processes | 马尔可夫不等式放概率论 |
| 估计、检验、充分统计量 | mathematical-statistics | 概率极限定理放概率论 |
| 熵、互信息、信道容量 | information-theory | 编码界放 coding-crypto |
| 插值、求积、线性求解的数值稳定性 | numerical-analysis | 正规方程作为代数恒等式放线性代数 |
| 凸性、KKT、对偶、梯度法 | optimization | 线性规划放 linear-programming |
| 单纯形、LP 对偶、整数规划的多面体陈述 | linear-programming | 一般 KKT 放 optimization |
| 刚体、连续介质 | mechanics | 能量泛函的分析性质放 PDE 或优化 |
| 采样、传递函数、滤波器的系统陈述 | signal-systems | 变换定义放调和分析 |
| 状态空间、能控能观、控制陈述下的 Lyapunov | control-theory | ODE 稳定性定理本身放 ode |
| 损失、softmax、注意力的模型恒等式 | machine-learning | 矩阵求导放线性代数 |
| 相机模型、RANSAC、几何最小二乘 | image-vision | 正规方程放线性代数；数值稳定性放数值分析 |
| 排队、库存 | operations-research | 最大流最小割的组合定理放图论 |

## 查阅表怎么挂

| 表 | 源在 |
| --- | --- |
| derivatives-integrals | 实分析、复分析、向量分析各自的文件 |
| series-expansions | 跟函数走，不单独立一份推导 |
| trig-identities | elementary-algebra/trigonometry.md（未建） |
| inequalities | 按上表拆开，不把不等式都堆进初等代数 |
| transforms | harmonic-analysis。归一化只在 notation.md |
| matrix-calculus | linear-algebra/matrix-calculus.md（未建） |
| special-functions | special-functions |
