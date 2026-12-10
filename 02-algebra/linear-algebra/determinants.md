# 行列式

方阵的行列式。全局符号见 [notation.md](../../00-meta/notation.md)。

## linalg-det-product

- 名称：乘积的行列式
- 别名：行列式乘法、det(AB)=det(A)det(B)、multiplicative property of determinants
- 状态：verified
- 取代：—
- 约定：无
- 来源：Horn, Roger A.; Johnson, Charles R. *Matrix Analysis*. 2nd ed. Cambridge University Press, 2013.

**条件.** $n$ 为正整数，$R$ 为交换环，$A,B\in R^{n\times n}$。域上的方阵是特例。

**陈述.**

$$
\det(AB)=\det(A)\det(B).
$$

**备注.** 非交换环上的行列式不使用这条 id。$A^{*}$ 是共轭转置，不是经典伴随矩阵 $\operatorname{adj}(A)$，见 notation.md。
