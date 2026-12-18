# 分解

矩阵的分解。全局符号见 [notation.md](../../00-meta/notation.md)。

## linalg-svd-existence

- 名称：奇异值分解的存在性
- 别名：奇异值分解、SVD、singular value decomposition
- 状态：verified
- 取代：—
- 约定：无
- 来源：Horn, Roger A.; Johnson, Charles R. *Matrix Analysis*. 2nd ed. Cambridge University Press, 2013. §2.6. 推导顺序见 [SVD-矩阵奇异值分解 —— 原理与几何意义](https://zhuanlan.zhihu.com/p/36546367)。

**条件.** $m,n\ge 1$，$M\in\mathbb{R}^{m\times n}$，$p:=\min(m,n)$。内积与范数按 [notation.md](../../00-meta/notation.md)。正交矩阵指满足 $Q^{\mathsf{T}}Q=I$ 的实方阵。

**陈述.** 存在 $U\in\mathbb{R}^{m\times m}$、$V\in\mathbb{R}^{n\times n}$ 与 $\Sigma\in\mathbb{R}^{m\times n}$，使 $U^{\mathsf{T}}U=I_m$，$V^{\mathsf{T}}V=I_n$，$M=U\Sigma V^{\mathsf{T}}$，并且存在整数 $0\le r\le p$ 与 $\sigma_1\ge\cdots\ge\sigma_r>0$（$r=0$ 时这组数为空），使

$$
\Sigma_{ii}=
\begin{cases}
\sigma_i, & 1\le i\le r,\\
0, & r<i\le p,
\end{cases}
\qquad
\Sigma_{ij}=0\quad(i\ne j).
$$

称 $\sigma_1,\dots,\sigma_r$ 为 $M$ 的非零奇异值，补上 $p-r$ 个 $0$ 后为 $M$ 的奇异值。等价地，

$$
M=\sum_{i=1}^{r}\sigma_i u_i v_i^{\mathsf{T}},
$$

其中 $u_i$ 是 $U$ 的第 $i$ 列，$v_i$ 是 $V$ 的第 $i$ 列。

**备注.** $\Sigma$ 是 $m\times n$ 的矩形对角阵，不是 $n\times m$：$m>n$ 时它在 $n\times n$ 对角块下方还有 $m-n$ 行零，$m<n$ 时它在 $m\times m$ 对角块右侧还有 $n-m$ 列零。紧致写法 $M=U_r\Sigma_r V_r^{\mathsf{T}}$ 中 $U_r\in\mathbb{R}^{m\times r}$，$\Sigma_r\in\mathbb{R}^{r\times r}$，$V_r\in\mathbb{R}^{n\times r}$，与这里的方阵 $U,V$ 不同。$\sigma_i$ 的降序列表由 $M$ 唯一确定；$U,V$ 不唯一：$(u_i,v_i)$ 同时变号仍成立，有重奇异值时还可在对应的子空间内作正交变换。复矩阵把转置换成共轭转置，证明相同。证明用到的实对称矩阵谱定理还没有 id。原知乎文章的 $Mx$ 展开式第二项有误：$v_1^{\mathsf{T}}x\,\sigma_2u_2$ 应为 $v_2^{\mathsf{T}}x\,\sigma_2u_2$。

**证明.** 记 $e_j$ 为 $\mathbb{R}^n$ 的第 $j$ 个标准基向量。

**第 1 步.** $M^{\mathsf{T}}M$ 的谱分解。$(M^{\mathsf{T}}M)^{\mathsf{T}}=M^{\mathsf{T}}M$，且对任意 $x\in\mathbb{R}^n$，

$$
\langle x,M^{\mathsf{T}}Mx\rangle=\langle Mx,Mx\rangle=\|Mx\|^2\ge 0,
$$

故 $M^{\mathsf{T}}M$ 实对称半正定。由实对称矩阵的谱定理，存在 $\mathbb{R}^n$ 的标准正交基 $v_1,\dots,v_n$ 与实数 $\lambda_1,\dots,\lambda_n$，使 $M^{\mathsf{T}}Mv_i=\lambda_i v_i$。此时

$$
\lambda_i=\langle v_i,M^{\mathsf{T}}Mv_i\rangle=\|Mv_i\|^2\ge 0.
$$

重排下标，使 $\lambda_1\ge\cdots\ge\lambda_n\ge 0$。

**第 2 步.** 奇异值与非零的 $u_i$。令 $\sigma_i:=\sqrt{\lambda_i}$，$r:=\#\{i:\lambda_i>0\}$。对 $1\le i,j\le n$，

$$
\langle Mv_i,Mv_j\rangle=v_i^{\mathsf{T}}M^{\mathsf{T}}Mv_j=\lambda_j\,v_i^{\mathsf{T}}v_j=\lambda_j\delta_{ij}.
$$

所以 $\|Mv_i\|^2=\lambda_i$；$i>r$ 时 $Mv_i=0$。对 $1\le i\le r$，此时 $\sigma_i>0$，令 $u_i:=\sigma_i^{-1}Mv_i$，则

$$
\langle u_i,u_j\rangle=\frac{\langle Mv_i,Mv_j\rangle}{\sigma_i\sigma_j}=\frac{\lambda_j\delta_{ij}}{\sigma_i\sigma_j}=\delta_{ij}.
$$

因此 $u_1,\dots,u_r$ 是一组标准正交向量。

**第 3 步.** 证明 $r=\operatorname{rank}M$。对 $x=\sum_{i=1}^{n}\xi_i v_i$，由第 2 步，

$$
\|Mx\|^2=\langle x,M^{\mathsf{T}}Mx\rangle=\sum_{i=1}^{n}\lambda_i\xi_i^2.
$$

故 $Mx=0$ 当且仅当 $\xi_1=\cdots=\xi_r=0$，即 $\ker M=\operatorname{span}\{v_{r+1},\dots,v_n\}$，$\dim\ker M=n-r$。由秩–零化度定理，$r=\operatorname{rank}M$；特别地 $r\le m$。

**第 4 步.** 扩充成标准正交基。若 $r<m$，取 $\{u_1,\dots,u_r\}^{\perp}$ 的一组基并作 Gram–Schmidt 正交化，得 $u_{r+1},\dots,u_m$，使 $u_1,\dots,u_m$ 是 $\mathbb{R}^m$ 的标准正交基（$r=0$ 时从任意一组基出发；$r=m$ 时无须扩充）。令

$$
U=[\,u_1\ \cdots\ u_m\,]\in\mathbb{R}^{m\times m},\qquad V=[\,v_1\ \cdots\ v_n\,]\in\mathbb{R}^{n\times n},
$$

则 $U^{\mathsf{T}}U=I_m$，$V^{\mathsf{T}}V=I_n$。令 $\Sigma\in\mathbb{R}^{m\times n}$ 满足 $\Sigma_{ii}=\sigma_i$（$1\le i\le r$），$\Sigma_{ii}=0$（$r<i\le p$），$\Sigma_{ij}=0$（$i\ne j$）。对 $1\le j\le r$，

$$
U\Sigma V^{\mathsf{T}}v_j=U\Sigma e_j=U(\sigma_j e_j)=\sigma_j u_j=Mv_j;
$$

对 $j>r$，$\Sigma e_j=0$ 且 $Mv_j=0$。因 $v_1,\dots,v_n$ 是 $\mathbb{R}^n$ 的一组基，$M=U\Sigma V^{\mathsf{T}}$。

**第 5 步.** 求和形式。$U\Sigma$ 的第 $i$ 列在 $1\le i\le r$ 时为 $\sigma_i u_i$，在 $i>r$ 时为零，故

$$
U\Sigma V^{\mathsf{T}}=\sum_{i=1}^{r}\sigma_i u_i v_i^{\mathsf{T}}.
$$

**第 6 步.** 由构造得到的关系。由 $U,V$ 正交，

$$
M^{\mathsf{T}}M=V\Sigma^{\mathsf{T}}\Sigma V^{\mathsf{T}}=V\operatorname{diag}(\lambda_1,\dots,\lambda_n)V^{\mathsf{T}},
$$

$$
MM^{\mathsf{T}}=U\Sigma\Sigma^{\mathsf{T}}U^{\mathsf{T}}=U\operatorname{diag}(\sigma_1^2,\dots,\sigma_r^2,0,\dots,0)U^{\mathsf{T}}.
$$

所以 $\lambda_i=\sigma_i^2$ 是 $M^{\mathsf{T}}M$ 的全部特征值，$\sigma_1^2,\dots,\sigma_r^2$ 是 $MM^{\mathsf{T}}$ 的非零特征值。 $\square$