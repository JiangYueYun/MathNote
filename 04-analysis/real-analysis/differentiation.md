# 微分

实变量的导数。全局符号见 [notation.md](../../00-meta/notation.md)。

## real-deriv-product

- 名称：乘积法则
- 别名：product rule、乘积法则
- 状态：verified
- 取代：—
- 约定：无
- 来源：Rudin, Walter. *Principles of Mathematical Analysis*. 3rd ed. McGraw-Hill, 1976.

**条件.** $a\in\mathbb{R}$。$f$ 与 $g$ 是定义在含 $a$ 的某个开区间上的实值函数，且都在 $a$ 处可导。

**陈述.**

$$
(fg)'(a)=f'(a)g(a)+f(a)g'(a).
$$

**备注.** 只要求在 $a$ 这一点可导。高阶 Leibniz 公式、复可导的乘积、Banach 代数值的乘积都另给 id，不并入本条。
