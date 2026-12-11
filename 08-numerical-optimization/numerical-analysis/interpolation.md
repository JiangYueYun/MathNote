# 插值

均匀步长矩形网格上的插值。全局符号见 [notation.md](../../00-meta/notation.md)。

## na-interp-bilinear

- 名称：双线性插值
- 别名：bilinear interpolation、格子上的双线性插值
- 状态：verified
- 取代：—
- 约定：无
- 来源：Weisstein, Eric W. Bilinear Interpolation. MathWorld—A Wolfram Web Resource. https://mathworld.wolfram.com/BilinearInterpolation.html

**条件.** $x,y\in\mathbb{R}$，$u,v\in[0,1]$，$p_0,p_1,p_2,p_3\in\mathbb{R}$。所考虑的函数定义在矩形 $[x,x+1]\times[y,y+1]$ 上，四个角点的值依次为 $p_0,p_1,p_2,p_3$，对应 $(x,y)$、$(x+1,y)$、$(x,y+1)$、$(x+1,y+1)$。固定其中一个变量时，函数对另一个变量是仿射的。

**陈述.** 这样的函数只有一个，记为 $Z$。先沿第一变量做线性插值，再沿第二变量做线性插值：

$$
\begin{aligned}
Z(x+u,y+v)
&=(1-v)\bigl((1-u)p_0+u p_1\bigr)+v\bigl((1-u)p_2+u p_3\bigr)\\
&=(1-u)(1-v)\,p_0+u(1-v)\,p_1+(1-u)v\,p_2+uv\,p_3.
\end{aligned}
$$

**备注.** 像素格子上，采样点落在整像素 $(x,y)$ 与 $(x+1,y+1)$ 之间时，$u=XX-x$，$v=YY-y$。这是单位步长矩形网格的读法。步长不是 $1$ 时先把格子映到单位步长，不另给 id。没有 $uv$ 项的平面 $a+bu+cv$ 一般不能同时配上四个角点。不平行于坐标轴的直线上，这条插值一般是二次的。先沿第二变量、再沿第一变量，得到同一个函数。
