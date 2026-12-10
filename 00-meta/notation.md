# 全局符号

本文件是符号和归一化的唯一约定。公式文件只引用这里的名称，不另写一套。

改约定只改本文件。已经 `verified` 的陈述若因此不再成立，把旧 id 标成 `superseded`，再写新 id。不要悄悄改旧陈述。

## 先锁定的三条

这三条会改变后文怎么写。其余约定服从它们。

### 自然数含 0

$$
\mathbb{N}=\{0,1,2,\ldots\},\qquad \mathbb{Z}^+=\{1,2,\ldots\}.
$$

正整数写 $\mathbb{Z}^+$，不把 $\mathbb{N}$ 当成从 1 开始。

### 傅里叶：普通频率，酉归一化

$\mathbb{R}$ 上的傅里叶变换取

$$
\hat f(\xi)=\int_{-\infty}^{\infty} f(x)\,e^{-2\pi i x\xi}\,dx,
$$

反演在公式自己的条件满足时写成

$$
f(x)=\int_{-\infty}^{\infty}\hat f(\xi)\,e^{2\pi i x\xi}\,d\xi.
$$

此约定下，对适用的 $f$，

$$
\widehat{f*g}=\hat f\,\hat g,\qquad \|f\|_2=\|\hat f\|_2.
$$

这两条里不再插入 $2\pi$。正式条目仍要单独立 id，并写明函数类。

角频率不是第二套定义。应用笔记若要用 $\omega$，写明代换 $\omega=2\pi\xi$，把常数写进该公式的陈述。选择这一约定，是因为它与 Stein、Shakarchi 的傅里叶分析导论一致，Plancherel 不带额外常数。

### 内积对第一变元线性

实列向量：

$$
\langle x,y\rangle = x^{\mathsf{T}} y.
$$

复列向量：对第一变元线性，对第二变元共轭线性，

$$
\langle x,y\rangle = y^{*} x.
$$

因此 $\langle cx,y\rangle=c\langle x,y\rangle$，且 $\langle x,cy\rangle=\overline{c}\langle x,y\rangle$。

Dirac 记号 $\langle\phi|\psi\rangle$ 对第二个槽线性，和这里相反。使用 Dirac 记号的文件必须在局部约定里声明，并且不在同一条公式里混用两套。

这一线性槽与 Rudin, *Real and Complex Analysis*（3rd ed., McGraw-Hill, 1987）一致。

## 集合与映射

- $\mathbb{Z}$、$\mathbb{Q}$、$\mathbb{R}$、$\mathbb{C}$ 是整数、有理数、实数、复数。
- $A\subset B$ 允许 $A=B$。真子集写 $A\subsetneq B$。
- 差集写 $A\setminus B$。
- 闭包写 $\operatorname{cl}(A)$，内部写 $\operatorname{int}(A)$，边界写 $\partial A$。复共轭写 $\overline{z}$。闭包不用上划线，避免和共轭冲突。
- 映射写 $f:A\to B$。复合是 $(f\circ g)(x)=f(g(x))$，先作用 $g$。
- $A:=B$ 表示用右边定义左边。
- $\equiv$ 在数论文件里是同余，模必须写出来。其他文件里若用 $\equiv$，在该文件的局部约定里说明含义。

## 函数

- $\log$ 是自然对数。以 2 为底写 $\log_2$，以 10 为底写 $\log_{10}$。不用 $\ln$ 和 $\log$ 表示两个不同的函数。
- 信息论里以 bit 为单位时写 $\log_2$。改用 nat 时在该公式的条件里写明，并使用 $\log$。
- 归一化 $\operatorname{sinc}$：

$$
\operatorname{sinc}(0)=1,\qquad \operatorname{sinc}(x)=\frac{\sin(\pi x)}{\pi x}\ (x\neq 0).
$$

未归一化的 $\sin x/x$ 就写成这个分式，不叫 $\operatorname{sinc}$。它和上面的傅里叶变换配套：矩形函数的变换是 $\operatorname{sinc}$。

## 线性代数与矩阵求导

- 向量默认是列向量。
- $I_n$ 是单位矩阵，零矩阵写 $0$。
- 转置是 $A^{\mathsf{T}}$。$A^{*}$ 是共轭转置 $\overline{A}^{\mathsf{T}}$，不是经典伴随矩阵。经典伴随矩阵写 $\operatorname{adj}(A)$。
- $\det$ 是行列式，$\operatorname{tr}$ 是迹。
- 未写下标的向量范数是欧氏范数 $\|x\|=\sqrt{\langle x,x\rangle}$。其他范数必须带下标。
- $\|A\|_2$ 是由欧氏范数诱导的算子范数，$\|A\|_F$ 是 Frobenius 范数。

矩阵求导：

- 标量对向量或矩阵的导数，形状与该变量相同。这和反向模式自动微分的结果一致。
- $F:\mathbb{R}^n\to\mathbb{R}^m$ 的 Jacobian 是 $m\times n$ 矩阵，第 $i$ 行第 $j$ 列是 $\partial F_i/\partial x_j$。
- 标量 $f$ 对矩阵 $A$ 的导数满足 $df=\sum_{ij}(\partial f/\partial A_{ij})\,dA_{ij}$。

布局自检（这是约定的直接推论，还不是公式条目）：实列向量满足 $\nabla_x(x^{\mathsf{T}} x)=2x$。

文献若使用 denominator layout，先换算再入库，不把两种布局同时当成标准。

## 级数与变换

### 傅里叶级数

周期 $1$：

$$
c_n(f)=\int_0^1 f(x)\,e^{-2\pi i nx}\,dx,\qquad
f\sim\sum_{n\in\mathbb{Z}} c_n(f)\,e^{2\pi i nx}.
$$

周期 $L>0$ 时

$$
c_n(f)=\frac{1}{L}\int_0^L f(x)\,e^{-2\pi i nx/L}\,dx.
$$

### 离散傅里叶变换

默认是非酉 DFT：

$$
X_k=\sum_{n=0}^{N-1} x_n e^{-2\pi i kn/N},\qquad
x_n=\frac{1}{N}\sum_{k=0}^{N-1} X_k e^{2\pi i kn/N}.
$$

两边都乘 $N^{-1/2}$ 的酉 DFT 是另一个映射，必须单独 id，不能冒充本定义。

### 拉普拉斯变换

默认单边，用于初值问题：

$$
(\mathcal{L}f)(s)=\int_0^{\infty} f(t)\,e^{-st}\,dt.
$$

下限默认是 $0$。某条公式需要 $0^{-}$ 时，写在该条的条件里。双边拉普拉斯是另一个变换，名称里要写明，并且不用 $\mathcal{L}$ 同时表示两者。

### z 变换

$$
X(z)=\sum_{n=-\infty}^{\infty} x[n]\,z^{-n}.
$$

使用它的公式必须写收敛区域。单边 $\sum_{n=0}^{\infty} x[n]z^{-n}$ 是另一个对象，名称里写「单边」。

普通生成函数 $\sum_n x_n z^n$ 不是 z 变换，归组合。二者差一个 $z\mapsto z^{-1}$。

### 小波

不指定默认母小波。每条公式写明母小波，以及归一化是 $L^1$ 还是 $L^2$。

### 特征函数

概率里的特征函数是

$$
\varphi_X(t)=\mathbb{E}[e^{itX}].
$$

它不是把傅里叶定义改一个符号。若 $X$ 有密度 $f$，则 $\varphi_X(t)=\hat f(-t/(2\pi))$。变换定理放在调和分析，特征函数的概率性质放在概率论。

## 概率

- 概率写 $\mathbb{P}$，期望写 $\mathbb{E}$，方差写 $\operatorname{Var}$，协方差写 $\operatorname{Cov}$。
- 条件期望写 $\mathbb{E}[X\mid\mathcal{G}]$。
- 同一文件里密度和质量都出现时，写 $f_X$ 与 $p_X$。

## 渐近

$f=O(g)$、$f=o(g)$、$f\sim g$、$f\asymp g$ 都必须写明趋向哪里。$f=O(g)$（$x\to a$）表示在 $a$ 的某个去心邻域里 $|f|\le C|g|$。$x\to\infty$ 时是对充分大的 $x$。

## 不默认的东西

- Einstein 求和不默认。索引要写出来。某文件若改用求和约定，在局部约定里声明。
- 不默认物理单位制，不默认 $\hbar=1$。需要时写在该公式的条件里。
