# 主题 README 模板

新主题目录里放一份 README，再在分支 README 的主题列表里加一行。公式文件等第一条公式出现再建，不提交空的公式文件。下面的相对路径按 `分支/主题/README.md` 来写。

```markdown
# 中文名

一句话：本主题收什么。

全局符号以 [notation.md](../../00-meta/notation.md) 为准。本主题不另立符号。
判定总表见 [taxonomy.md](../../00-meta/taxonomy.md)。
id 前缀：`prefix`。

## 不放这里

- 易混内容放到 [目标主题](../other/README.md)。

## 文件

尚无。第一条公式按 [formula-template.md](../../00-meta/formula-template.md) 写入新文件，并登记到文件表。
```

主题内的局部符号若真有需要，加一节「局部约定」，并声明它只在本主题有效。不要在局部约定里改傅里叶归一化、内积线性槽或自然数是否含 0。

图放在该主题下的 `figures/`，用相对路径引用。
