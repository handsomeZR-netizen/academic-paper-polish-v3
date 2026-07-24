# 03 · Related Work / Literature Review

维度侧重：**narrative + rigor**。

Related Work 不是“列祖宗”，而是**礼貌地说明前人解决了什么、还留下什么位置，而本文正好站在那里**。

## 导航

1. 组织原则；2. 小节结构；3. 赞美后转刀；4. 与 Introduction 的区别；5. 结尾定位；6. 常见问题；7. 输出格式。

---

## 1. 组织原则

按问题脉络组织，不按读文献的时间顺序组织。

### 常见分类方式

#### CS / ML

```text
Traditional / statistical approaches
→ neural / deep approaches
→ structure-aware / task-specific approaches
→ closest work and how this paper differs
```

#### 社科 / 教育 / 心理

```text
Foundational theory
→ empirical evidence on the broad phenomenon
→ intervention/mechanism-specific work
→ unresolved gap addressed by this study
```

#### 文献综述 / 理论论文

```text
Conceptual tradition A
→ Conceptual tradition B
→ Points of convergence/conflict
→ Integrative framework proposed here
```

---

## 2. 每个小节的理想结构

不必机械五句俱全，但逻辑上应覆盖：

```text
这类工作研究什么
→ 代表性发现/方法
→ 它的价值
→ 它对本文问题仍不够的地方
→ 过渡到下一类或本文
```

### 可用句式

```text
Prior work on [A] has established [B].
However, these studies typically assume [C], making it difficult to determine [D].
Our work differs by focusing on [E].
```

```text
Whereas this line of research treats [X] as a general context, the present study isolates [Y] as the active mechanism.
```

```text
These approaches improve [metric/task], but they do not directly address [specific limitation], which is central to [this paper’s problem].
```

---

## 3. “赞美后转刀”

成熟写法不是说前人错，而是说前人解决的是另一个层级的问题。

弱写法：

```text
However, few studies have studied our method.
```

强写法：

```text
These studies demonstrate that block-based environments can support engagement and fluency. However, they do not isolate whether counterexample feedback, rather than the environment itself, drives rule-boundary revision.
```

这种写法更像论文，因为它承认前人价值，同时精确切出本文空间。

---

## 4. 与 Introduction 的区别

| Introduction | Related Work |
|---|---|
| 为了引出研究问题 | 为了定位本文与前人关系 |
| 文献少而有方向 | 文献更系统，但仍不堆砌 |
| 重点是 gap 的必要性 | 重点是本文在脉络中的增量 |
| 结尾给目的/贡献 | 结尾给定位与过渡 |

---

## 5. Related Work 结尾定位段

每个 Related Work 末尾建议有一个定位段：

```text
Taken together, prior work has shown [what is known]. Yet it remains unclear [specific gap]. The present study addresses this gap by [high-level positioning], enabling [what can now be tested/shown].
```

CS/ML 可写：

```text
In contrast to methods that [dominant assumption], our approach [key difference]. This distinction allows us to [benefit], which we test in Section [X].
```

---

## 6. 常见问题与修法

| 问题 | 修法 |
|---|---|
| 逐篇罗列，每段一个作者 | 合并成研究路线 |
| 每节都以 “X et al. proposed...” 开头 | 改成类别主题句 |
| 批评空泛 | 改成与本文任务直接相关的局限 |
| 方法细节过多 | 移到 Method |
| 重复 Introduction | 删大背景，保留定位 |
| 没有结尾定位段 | 加 “known → unknown → present work” |

---

## 7. 可替换输出格式

```text
【Revised Related Work】
<完整可替换正文或 LaTeX 代码块>

【Change Log】
- Narrative: 将文献从逐篇罗列改为 X/Y/Z 三类路线。
- Framing: 在每类结尾补充与本文定位相关的 gap。
- Rigor: 用 [citation needed] 标注需补真实代表文献处。
- Format: 统一 subsection 标题与引用体例。

【Need to verify/fill】
- [citation needed] ...
```
