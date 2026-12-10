# 书写规范

源稿用 Markdown。公式用 KaTeX 能渲染的 LaTeX 子集来写，这样换到 MathJax 或常见静态博客时仍然可用。

## id

- 形式：`前缀.短名`，全小写，段内用 `-`。例如 `linalg.det.product`。
- 前缀由主题固定，见文末的表。前缀一旦有公式使用，就不再修改。
- id 创建后不改含义。写错了：新建 id，旧节标成 `superseded` 并指向新 id。旧标题留着，已经发出的链接还能打开。
- 条件不同才新建 id。只是换了一套等价符号时，在备注里写翻译，不新建。

## 锚点

公式节的标题就是 id 把 `.` 换成 `-`：

```markdown
## linalg-det-product
```

链接写 `#linalg-det-product`。不要用中文标题做公式锚点，各渲染器的转义不一致。不要用 `\label`、`\tag`、`\eqref`。博文里的 (1)(2) 在发表时再编。

## 公式

- 行内公式用 `$...$`，独立公式用单独成行的 `$$`。
- 定义用 `:=`。不用 `\coloneqq`。
- 不用 `\newcommand`、`\def`、`\DeclareMathOperator`。宏出不了这篇文件。需要运算符时用 `\operatorname`。
- 可用 `aligned`、`align`、`cases`、`pmatrix`、`bmatrix`。不用 `eqnarray`。
- 交换图不要用 TeX 宏包画。放到主题目录的 `figures/`，格式用 SVG。
- 中文标点放在数学模式外面。

## 状态

| 状态 | 含义 |
| --- | --- |
| draft | 写下了，条件或来源还没核对完 |
| verified | 条件、陈述、约定、来源都核对过 |
| superseded | 被另一条 id 取代。标题和本节保留 |

## id 前缀

| 主题 | 前缀 |
| --- | --- |
| 01-foundations/logic | `logic` |
| 01-foundations/set-theory | `set` |
| 01-foundations/category-theory | `cat` |
| 01-foundations/number-systems | `numsys` |
| 02-algebra/elementary-algebra | `elem` |
| 02-algebra/linear-algebra | `linalg` |
| 02-algebra/abstract-algebra | `absalg` |
| 02-algebra/commutative-algebra | `commalg` |
| 02-algebra/galois-theory | `galois` |
| 02-algebra/representation-theory | `rep` |
| 03-number-theory/elementary | `nt` |
| 03-number-theory/analytic | `ant` |
| 03-number-theory/algebraic | `algnt` |
| 04-analysis/real-analysis | `real` |
| 04-analysis/measure-theory | `measure` |
| 04-analysis/complex-analysis | `complex` |
| 04-analysis/functional-analysis | `fa` |
| 04-analysis/harmonic-analysis | `harmonic` |
| 04-analysis/ode | `ode` |
| 04-analysis/pde | `pde` |
| 04-analysis/special-functions | `special` |
| 04-analysis/vector-calculus | `vec` |
| 05-geometry-topology/euclidean-geometry | `eucl` |
| 05-geometry-topology/analytic-geometry | `angeo` |
| 05-geometry-topology/differential-geometry | `diffgeo` |
| 05-geometry-topology/algebraic-geometry | `alggeo` |
| 05-geometry-topology/point-set-topology | `top` |
| 05-geometry-topology/algebraic-topology | `algtop` |
| 06-discrete/combinatorics | `comb` |
| 06-discrete/graph-theory | `graph` |
| 06-discrete/order-lattice | `order` |
| 06-discrete/coding-crypto | `code` |
| 07-probability-statistics/probability-theory | `prob` |
| 07-probability-statistics/stochastic-processes | `stoch` |
| 07-probability-statistics/mathematical-statistics | `stat` |
| 07-probability-statistics/information-theory | `info` |
| 08-numerical-optimization/numerical-analysis | `na` |
| 08-numerical-optimization/optimization | `opt` |
| 08-numerical-optimization/linear-programming | `lp` |
| 09-applied/mechanics | `mech` |
| 09-applied/signal-systems | `signal` |
| 09-applied/control-theory | `ctrl` |
| 09-applied/machine-learning | `ml` |
| 09-applied/image-vision | `vision` |
| 09-applied/operations-research | `ops` |
