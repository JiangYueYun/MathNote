# 写入一条公式

先读 [taxonomy.md](00-meta/taxonomy.md) 和 [notation.md](00-meta/notation.md)。线性代数是主题内怎么切文件的样板，见 [linear-algebra/README.md](02-algebra/linear-algebra/README.md)。

## 落位

1. 在 [alias-index.md](00-meta/alias-index.md) 和全文里搜别名、可能的 id。已有同一陈述就不要再写。
2. 用判定表选唯一主题。拿不准时改判定表，不在两个目录各写一份。
3. 打开该主题的 README。目标文件已在，就追加一节。不在，就新建文件，并在 README 的文件表登记。一个文件只服务一个检索意图。
4. 按 [formula-template.md](00-meta/formula-template.md) 写。样例是 [linalg-det-product](02-algebra/linear-algebra/determinants.md#linalg-det-product) 和 [real-deriv-product](04-analysis/real-analysis/differentiation.md#real-deriv-product)。
5. 对照 notation.md。不在公式文件里重写傅里叶、内积线性槽、自然数是否含 0。
6. 这条会被查表检索时，在 `90-tables` 对应文件加一行：一句结论、id、链接。不抄条件和证明。
7. `09-applied` 需要工程读法时，只写多出来的假设、记号差异和回链。
8. 在 alias-index 给中文名和有用的英文名各一行。歧义别名不收。

图放在主题目录的 `figures/`，用相对路径。不要建仓库级图片目录。

## 命名

- 目录：英文小写，单词用 `-`。数字前缀只用于一级目录。`90`–`99` 留给视图。
- 文件：英文小写，一个检索意图一个文件。
- id：`前缀.短名`。前缀表在 [writing-style.md](00-meta/writing-style.md)。前缀一旦被公式使用就不再改。
- 标题锚点：id 的 `.` 换成 `-`。例如 `linalg.det.product` 的标题是 `## linalg-det-product`。

## 评审清单

- [ ] 不是已有 id 的重复陈述
- [ ] 主题符合判定表，只有一个源
- [ ] id 符合该主题前缀，标题锚点由 id 换成连字符
- [ ] 条件写清了变量类型、定义域和收敛性
- [ ] 陈述是一块 display math，没有依赖文件外的宏
- [ ] 全局约定只引用 notation.md，没有另立一套
- [ ] 状态是 `draft` 或 `verified`。`verified` 的来源能找回，且没有编造定理编号
- [ ] 别名没有用跨主题的歧义词
- [ ] 需要查表时，视图里有一行链接，没有第二份证明
- [ ] 应用目录没有把纯数学陈述再抄一遍
- [ ] 主题 README 的文件表和 alias-index 已更新
- [ ] 公式在 KaTeX 子集里能渲染

没核对完就留 `draft`。
