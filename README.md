# MathNote

数学公式的源稿，用来准备以后的博文。这里不发表文章。

一条公式一个 id，只在一个文件里写完整陈述。`90-tables` 是查阅视图。`09-applied` 只写应用形态和回链。

## 怎么查

- 按中文或英文别名：[alias-index.md](00-meta/alias-index.md)
- 按结论查表：[90-tables](90-tables/README.md)
- 写一条新公式：[CONTRIBUTING.md](CONTRIBUTING.md)

## 已经锁定的约定

下面三条会改变公式怎么写。其余符号都在 [notation.md](00-meta/notation.md)，只在那里改。

- 自然数含 0。正整数写 $\mathbb{Z}^+$。
- 傅里叶变换用普通频率的酉归一化，正变换是 $e^{-2\pi i x\xi}$。
- 内积对第一变元线性。复向量上 $\langle x,y\rangle=y^{*}x$。

## 分类树

```
MathNote/
├─ README.md
├─ CONTRIBUTING.md
├─ .gitattributes              # 统一 LF，避免 Windows/macOS 换行抖动
├─ .editorconfig
├─ .gitignore
│
├─ 00-meta/                    # 规则，不放公式
│  ├─ taxonomy.md              # 唯一归宿和易混判定
│  ├─ notation.md              # 全局符号，含傅里叶等约定
│  ├─ formula-template.md
│  ├─ topic-template.md
│  ├─ writing-style.md         # id、锚点、KaTeX 子集
│  └─ alias-index.md
│
├─ 01-foundations/             # 逻辑与集合；范畴论按习惯放这里
│  ├─ logic/                   # 命题、谓词、证明技术、量词律
│  ├─ set-theory/              # 集合代数、关系、基数、选择公理
│  ├─ category-theory/         # 函子、自然变换、极限
│  └─ number-systems/          # 自然数到复数、序、构造
│
├─ 02-algebra/                 # 不含代数几何
│  ├─ elementary-algebra/      # 因式、韦达、不等式、部分分式、三角恒等式
│  ├─ linear-algebra/          # 矩阵、谱、分解、内积、矩阵求导
│  ├─ abstract-algebra/        # 群环域、模、Sylow、同态定理
│  ├─ commutative-algebra/     # 理想、局部化、诺特环
│  ├─ galois-theory/           # 域扩张、可解性、尺规作图
│  └─ representation-theory/   # 特征标、不可约表示、Schur
│
├─ 03-number-theory/
│  ├─ elementary/              # 同余、CRT、二次剩余、欧拉函数
│  ├─ analytic/                # ζ、素数定理、Dirichlet 级数
│  └─ algebraic/               # 代数数域、类群、p-adic
│
├─ 04-analysis/
│  ├─ real-analysis/           # 极限、连续、微分、Riemann、级数
│  ├─ measure-theory/          # σ-代数、测度、Lebesgue、收敛定理
│  ├─ complex-analysis/        # 全纯、Cauchy、留数、级数展开
│  ├─ functional-analysis/     # 赋范空间、内积、对偶、算子谱
│  ├─ harmonic-analysis/       # Fourier、Laplace、z 变换、卷积、小波
│  ├─ ode/                     # 线性系统、稳定性、Sturm-Liouville
│  ├─ pde/                     # 分类、Green 函数、弱形式、特征展开
│  ├─ special-functions/       # 补：Γ、Bessel、正交多项式。表不能当源
│  └─ vector-calculus/         # 补：R^n 上的梯度、散度、经典 Stokes
│
├─ 05-geometry-topology/       # 含代数几何
│  ├─ euclidean-geometry/      # 三角形、圆、相似
│  ├─ analytic-geometry/       # 圆锥曲线、曲面、二次型的几何
│  ├─ differential-geometry/   # 流形、度量、曲率、联络、微分形式
│  ├─ algebraic-geometry/      # 簇、概形、上同调
│  ├─ point-set-topology/      # 开闭、紧、连通、商
│  └─ algebraic-topology/      # 同伦、同调、基本群
│
├─ 06-discrete/
│  ├─ combinatorics/           # 计数、容斥、生成函数、Pólya
│  ├─ graph-theory/            # 连通、匹配、着色、谱、流
│  ├─ order-lattice/           # 偏序、格、布尔代数
│  └─ coding-crypto/           # 码的界、有限域上的码、RSA/ECC 的恒等式
│
├─ 07-probability-statistics/  # 信息论放在这里
│  ├─ probability-theory/      # 概率空间、条件期望、极限定理
│  ├─ stochastic-processes/    # 马尔可夫过程、布朗运动、鞅
│  ├─ mathematical-statistics/ # 估计、检验、充分统计量
│  └─ information-theory/      # 熵、互信息、信道容量
│
├─ 08-numerical-optimization/  # 数值分析与优化
│  ├─ numerical-analysis/      # 插值、数值积分、线性求解、稳定性
│  ├─ optimization/            # 凸性、KKT、对偶、梯度法
│  └─ linear-programming/      # 单纯形、对偶、整数规划
│
├─ 09-applied/                 # 应用形态：额外假设、工程记号、回链
│  ├─ mechanics/               # 刚体、连续介质、能量法
│  ├─ signal-systems/          # 采样、传递函数、滤波器的系统读法
│  ├─ control-theory/          # 状态空间、能控能观、控制中的 Lyapunov
│  ├─ machine-learning/        # 损失、softmax、注意力的模型恒等式
│  ├─ image-vision/            # 卷积的成像用法、相机、RANSAC
│  └─ operations-research/     # 排队、库存、网络流的模型
│
└─ 90-tables/                  # 视图。90–99 都只放结论和链接
   ├─ derivatives-integrals.md
   ├─ series-expansions.md
   ├─ trig-identities.md
   ├─ inequalities.md
   ├─ transforms.md
   ├─ matrix-calculus.md
   └─ special-functions.md
```

## 使用约定

1. 一条命题只有一个源。条件不同才新建 id。只换符号不新建。
2. `00-meta` 不放公式。
3. `90-tables` 只放一句结论和链接，不放条件，不放证明。
4. `09-applied` 不重写 `01`–`08` 已有的陈述。没有纯数学对应物的命题，例如针孔相机，源可以放在这里。
5. 不设全书式公式编号。链接用 id 对应的标题锚点。博文编号在发表时再编。
6. Markdown 里的公式限制在 KaTeX 能渲染的子集。规范见 [writing-style.md](00-meta/writing-style.md)。
7. 主题目录保持现成。公式文件在第一条公式写入时再建，不提交空文件。

## 现在有什么

目录、约定、模板，以及五条公式：行列式乘法、乘积法则、双线性插值、奇异值分解的存在性、Householder 法向正交基。其余主题只有范围，还没有公式。

## 结构取舍

一级目录按数学分支走，不按单篇博文走。博文可以跨主题链接。

相对最初的草图，分析下面多了 `special-functions` 和 `vector-calculus`。特殊函数若只活在查阅表里，表就变成了源。$\mathbb{R}^n$ 上的向量分析既不是极限章节，也不是流形上的外微分。判定细节在 [taxonomy.md](00-meta/taxonomy.md)。

MSC 编号只用来对照，不决定一条公式的落点。
