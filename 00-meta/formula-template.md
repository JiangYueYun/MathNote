# 公式模板

复制下面这一节，追加到主题内的目标文件。不要为这一条单独建仓库。占位符都要换成实际内容。占位 id 不要写进 [alias-index.md](alias-index.md)。

对照已写好的两节：

- [linalg-det-product](../02-algebra/linear-algebra/determinants.md#linalg-det-product)
- [real-deriv-product](../04-analysis/real-analysis/differentiation.md#real-deriv-product)

```markdown
## prefix-slug

- 名称：
- 别名：
- 状态：draft
- 取代：—
- 约定：无
- 来源：

**条件.**

**陈述.**

$$
$$

**备注.**
```

字段：

| 字段 | 写法 |
| --- | --- |
| 标题 | id 里的 `.` 换成 `-`。这就是链接锚点 |
| 名称 | 中文短名 |
| 别名 | 中英均可，用顿号分开。跨主题的歧义词不收，例如单独的 Leibniz rule |
| 状态 | `draft`、`verified`、`superseded` 之一 |
| 取代 | 只有 `superseded` 时填新 id，否则 `—` |
| 约定 | 依赖全局约定时写出 notation.md 里的名称，例如「傅里叶：普通频率、酉归一化」。没有就写「无」 |
| 来源 | 书目或论文，写到能找回的粒度。不写没有核对过的定理编号。由定义直接验证时，写明定义所在的 id |
| 条件 | 变量属于什么、在哪一类函数上、要什么收敛性。条件不写进陈述，这条公式就不完整 |
| 陈述 | 以一块 display math 为主 |
| 备注 | 易错点、这条不包含什么、和别的 id 的关系。证明不写在这里 |

`verified` 要求条件、陈述、约定和来源都核对过。没核对完就留 `draft`。
