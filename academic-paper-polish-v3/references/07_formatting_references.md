# 07 · Formatting, References, Tables, Figures

维度侧重：**format + rigor**。

格式不是最后的装饰。混用体例会让论文显得不成熟，也容易暴露作者没有按目标 venue 准备。

## 导航

1. 通用原则；2. APA 7；3. CS/ML LaTeX；4. References；5. 表改图；6. 输出格式。

---

## 1. 通用原则

- 先定目标体例：APA / IEEE / ACM / ACL / NeurIPS / Elsevier / journal-specific。
- 只在最后统一格式；不要在结构还没定稿时反复改编号。
- 改格式不等于改内容：不要改真实数字、文献元数据、实验结果。
- 每次改动都要检查交叉引用：Section、Table、Figure、Appendix。

---

## 2. APA 7 常见要求

### 标题层级

| Level | 格式 |
|---|---|
| 1 | 居中、加粗、Title Case |
| 2 | 左对齐、加粗、Title Case |
| 3 | 左对齐、加粗、斜体、Title Case |
| 4 | 缩进、加粗、句末句号，正文同行开始 |
| 5 | 缩进、加粗、斜体、句末句号，正文同行开始 |

常见错误：把普通段首加粗当四级标题；二级标题斜体；标题层级跳跃。

### 统计符号

统一：

```text
M, SD, SE, B, β, t, F, χ², p, r, d, g, OR, 95% CI, N, n, df
```

- p 小写斜体；
- β 不写 Beta；
- B 与 β 含义分清；
- effect size 选 Cohen's d 或 Hedges' g 后全文统一；
- p 值风格按目标体例统一，如 APA 常写 `p = .032`。

### 表图

APA 表：

```text
Table 1
Descriptive Statistics by Condition

Note. ...
```

APA 图：

```text
Figure 1
Participant Flow Diagram

Note. ...
```

---

## 3. CS / ML LaTeX 常见要求

- 使用模板提供的 `\section`、`\subsection`、`\subsubsection`。
- 不手工写粗体伪标题。
- 模型名用统一宏，例如 `\newcommand{\method}{ModelName}`。
- 数学记号首次出现即定义。
- Algorithm、Figure、Table 的 caption 自足。
- 表格中最优/次优标注要与正文一致。
- 引用命令按模板：`\cite`、`\citet`、`\citep` 不混乱。

---

## 4. References

### 硬规则

- 只改引用格式，不编造文献元数据。
- 缺 DOI、页码、venue 时标注 `[verify]`，不要猜。
- 正文每个引用必须在 references 中存在；references 中未被引用的条目要检查是否保留。
- 同一文献不要重复多个版本，除非确有需要。

### APA 例子

```text
Author, A. A., & Author, B. B. (Year). Title of article. Journal Title, volume(issue), page–page. https://doi.org/...
```

### BibTeX 检查点

- author 字段是否正确保留大小写；
- title 中专有名词是否用 `{}` 保护；
- venue / booktitle / journal 是否正确；
- year 是否真实；
- arXiv 与正式发表版本是否混用。

---

## 5. 表改图规则

适合改图：
- 流程；
- 机制链；
- 架构；
- 实验程序；
- conceptual framework。

不适合改图：
- 精确数值；
- 变量定义；
- 超参表；
- baseline 数据；
- regression coefficients。

图代码要求：
- matplotlib；
- 文件存到 `Fig/`；
- 同时存 PNG/PDF，若用户需要；
- 不用遮挡主数据的大块文本框；
- `\includegraphics` 路径与真实文件名一致。

---

## 6. 可替换输出格式

```text
【Formatting Fix List】
1. ...
2. ...

【Revised Text / LaTeX】
<代码块>

【Reference Issues to Verify】
- [verify] DOI missing for ...
- [verify] duplicate entries: ...

【Cross-reference Issues】
- Figure [fill] referenced before definition.
```
