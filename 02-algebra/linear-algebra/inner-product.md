# 内积与正交

内积空间中的正交性。全局符号见 [notation.md](../../00-meta/notation.md)。

## linalg-householder-basis

- 名称：Householder 法向正交基
- 别名：Householder 正交基、Duff 正交基、正交补的标准正交基、orthonormal basis from a unit vector
- 状态：verified
- 取代：—
- 约定：无
- 来源：Duff, Tom; Burgess, James; Christensen, Per; Hery, Christophe; Kensler, Andrew; Liani, Max; Villemin, Ryusuke. *Building an Orthonormal Basis, Revisited*. Journal of Computer Graphics Techniques 6(1), 2017. https://jcgt.org/published/0006/01/01/

**条件.** $n=(x,y,z)^{\mathsf{T}}\in\mathbb{R}^3$ 且 $\|n\|=1$。$e_x,e_y,e_z$ 是 $\mathbb{R}^3$ 的标准基。

**陈述.** 记

$$
s:=\operatorname{copysign}(1,z),\qquad
v:=n+s e_z,\qquad
H:=I_3-\frac{2vv^{\mathsf{T}}}{v^{\mathsf{T}}v},\qquad
a:=-\frac{1}{s+z}.
$$

则 $H$ 是正交矩阵，$Hn=-se_z$，并且

$$
t_1:=He_x=\begin{pmatrix}1+s a x^2\\ s a x y\\ -s x\end{pmatrix},\qquad
t_2:=sHe_y=\begin{pmatrix}a x y\\ s+a y^2\\ -y\end{pmatrix}
$$

是 $n^\perp$ 的一组标准正交基，且 $t_1\times t_2=n$。

**备注.** $s=\operatorname{copysign}(1,z)\in\{1,-1\}$ 取 $z$ 的符号，$z=0$ 时取 $1$。由 $s^2=1$ 有 $1+sz=1+|z|\ge1$，$|s+z|=1+|z|\ge1$，所以 $v^{\mathsf{T}}v=2(1+sz)$ 与 $s+z$ 都不为零，$z=\pm1$ 也不例外。$t_1$ 与 $t_2$ 的两个分量式就是 Duff 等的公式，分别记为 $T$ 与 $B$。$t_1,t_2$ 是 $n^\perp$ 的一组标准正交基；绕 $n$ 的任意旋转给出另一组。$t_1\times t_2=n$ 把定向固定下来；只用 $He_x,He_y$ 时叉积是 $sn$，$s=-1$ 时为左手系。

**证明.**

**第 1 步（$v$ 与 $H$ 的定义域）.** 由 $s=\operatorname{copysign}(1,z)$ 得 $s\in\{1,-1\}$ 且 $sz=|z|$。于是

$$
v^{\mathsf{T}}v=x^2+y^2+(z+s)^2=1+2sz+s^2=2(1+sz)\ge2,
\qquad
v^{\mathsf{T}}n=1+sz .
$$

所以 $v\ne0$，$H$ 的分母 $v^{\mathsf{T}}v$ 不为零。$H^{\mathsf{T}}=H$，且

$$
H^2=\Bigl(I_3-\frac{2vv^{\mathsf{T}}}{v^{\mathsf{T}}v}\Bigr)^2
=I_3-\frac{4vv^{\mathsf{T}}}{v^{\mathsf{T}}v}
+\frac{4\,v(v^{\mathsf{T}}v)v^{\mathsf{T}}}{(v^{\mathsf{T}}v)^2}
=I_3,
$$

故 $H^{\mathsf{T}}H=H^2=I_3$，$H$ 是正交矩阵。又有

$$
Hn=n-\frac{2v(v^{\mathsf{T}}n)}{v^{\mathsf{T}}v}
=n-\frac{2v(1+sz)}{2(1+sz)}=n-v=-se_z .
$$

**第 2 步（$He_x,He_y$ 是 $n^\perp$ 的标准正交基）.** $H$ 正交，故 $\|He_x\|=\|He_y\|=1$，且 $(He_x)^{\mathsf{T}}(He_y)=e_x^{\mathsf{T}}H^{\mathsf{T}}He_y=0$。又 $H^{\mathsf{T}}=H$，$Hn=-se_z$，所以

$$
(He_x)^{\mathsf{T}}n=e_x^{\mathsf{T}}Hn=-s\,e_x^{\mathsf{T}}e_z=0,\qquad
(He_y)^{\mathsf{T}}n=e_y^{\mathsf{T}}Hn=-s\,e_y^{\mathsf{T}}e_z=0 .
$$

$He_x,He_y$ 线性无关，且在二维空间 $n^\perp$ 中，故是 $n^\perp$ 的一组标准正交基。

**第 3 步（定向）.** $Hv=-v$，而 $Hw=w$ 对 $w\perp v$ 成立，所以 $H$ 的特征值为 $-1,1,1$，$\det H=-1$。对正交矩阵 $Q$ 有 $(Qu)\times(Qw)=\det(Q)\,Q(u\times w)$。取 $Q=H$：

$$
(He_x)\times(He_y)=-H(e_x\times e_y)=-He_z .
$$

由 $Hn=-se_z$ 与 $H^2=I_3$ 得 $H(-se_z)=n$，即 $He_z=-sn$。所以 $(He_x)\times(He_y)=sn$。令 $t_1=He_x$，$t_2=sHe_y$，由 $s^2=1$ 得 $t_1\times t_2=n$；同时 $s=\pm1$ 不改变标准正交性。

**第 4 步（分量形式）.** 令 $a=-1/(s+z)$。由 $s^2=1$ 有 $1+sz=s(s+z)$，所以

$$
\frac{1}{1+sz}=\frac{s}{s+z}=-sa .
$$

再由 $(v^{\mathsf{T}}e_x)=x$、$(v^{\mathsf{T}}e_y)=y$，

$$
He_x=e_x-\frac{2v(v^{\mathsf{T}}e_x)}{v^{\mathsf{T}}v}
=e_x-\frac{x\,v}{1+sz}=e_x+s a x\,v .
$$

代入 $v=(x,y,z+s)^{\mathsf{T}}$ 并用 $a(z+s)=-1$，得分量

$$
He_x=\begin{pmatrix}1+s a x^2\\ s a x y\\ s a x(z+s)\end{pmatrix}
=\begin{pmatrix}1+s a x^2\\ s a x y\\ -s x\end{pmatrix}.
$$

同法

$$
He_y=e_y-\frac{y\,v}{1+sz}=e_y+s a y\,v
=\begin{pmatrix}s a x y\\ 1+s a y^2\\ -s y\end{pmatrix}.
$$

最后乘上 $s$，用 $s^2=1$，得

$$
t_2=sHe_y=\begin{pmatrix}a x y\\ s+a y^2\\ -y\end{pmatrix}.\qquad\square
$$