# 02 · Introduction

维度侧重：**narrative + framing**。

Introduction 的任务不是“介绍所有背景”，而是让读者觉得：**这个研究问题是从领域现状中自然长出来的。**

## 导航

1. 核心结构；2. Introduction 与 Related Work 的边界；3. 常见问题；4. 输出格式。

---

## 1. 核心结构：漏斗 + 刀口

```text
P1 背景与重要性
→ P2 已有研究做到了什么
→ P3 已有研究还缺什么
→ P4 本文为何这样切入
→ P5 研究问题/假设/贡献
```

### P1：背景与重要性

目标：让人知道为什么这个问题值得研究。

写法：
- 从具体领域问题切入，不要从宇宙级背景开始。
- 可用一个具体情境、矛盾、数字或现实痛点做 hook。
- 不要第一段就进入实验设计、机制定义、假设编号。

坏开头：

```text
In recent years, artificial intelligence has developed rapidly.
```

更好：

```text
Children often succeed on familiar programming tasks yet fail when the underlying rule boundary shifts.
```

### P2：已有研究做到了什么

目标：承认前人贡献，建立读者信任。

写法：
- 把文献压成 2–3 类路线，而不是逐篇列举。
- 每类只讲与本文缺口相关的贡献。
- 引用必须真实可核验；没有来源就标 `[citation needed]`。

### P3：核心缺口

目标：把 gap 写成“真实限制”，不是空泛 “few studies”。

弱 gap：

```text
Few studies have examined this topic.
```

强 gap：

```text
Existing studies show that block-based environments can support engagement, but they rarely isolate which instructional mechanism drives rule-boundary revision.
```

更强：

```text
Thus, it remains unclear whether the observed gains reflect the programming platform itself, increased exposure, or a specific counterexample-based mechanism.
```

### P4：本文切入点

目标：让研究目的从 gap 里自然出现。

写法：

```text
To address this gap, the present study isolates [mechanism] within [context] and tests its effect on [outcome].
```

注意：这里可以简要定义机制，但不要把 Method 全搬进来。

### P5：研究问题 / 假设 / 贡献

#### 实证轨

```text
The present study tested whether [IV/intervention] improves [primary outcome] relative to [control].
We preregistered / specified the following hypotheses:
H1: ...
H2: ...
```

如果没有预注册，不要写 preregistered。探索性问题要标明 exploratory。

#### CS / ML 轨

贡献建议 2–4 条，不强制 3 条。每条都必须对应 gap、method、result。

```latex
Our contributions are as follows:
\begin{itemize}
    \item \textbf{A mechanism:} We propose ...
    \item \textbf{An implementation:} We instantiate ...
    \item \textbf{Evidence:} We show ... on ...
\end{itemize}
```

避免把“we conduct extensive experiments”单独当贡献。实验通常是证据，不一定是贡献。

---

## 2. 引言和 Related Work 的边界

Introduction：只讲足够引出研究问题的文献。  
Related Work：系统定位你和前人路线的关系。

如果 Introduction 变成文献清单，删；如果 Related Work 重复大背景，删。

---

## 3. 常见问题与修法

| 问题 | 修法 |
|---|---|
| 开头太大、太空 | 换成具体问题或反差 |
| 第一段就出现研究目的 | 往后移，让文献缺口先铺垫 |
| 文献一篇篇堆 | 合并成 2–3 类路线 |
| gap 只是 “few studies” | 改成机制、设计、对象、证据层面的具体缺口 |
| 贡献和前文局限对不上 | 用 claim-evidence matrix 重排 |
| 目的突然出现 | 用 “To address this gap...” 承接 |

---

## 4. 可替换输出格式

输出改后 Introduction 时，按以下格式：

```text
【Revised Introduction】
<完整可替换正文或 LaTeX 代码块>

【Change Log】
- Narrative: 将研究目的从第 X 段移到文献缺口之后。
- Framing: 将 gap 从 “few studies” 改为 “平台效应 vs 机制效应未被隔离”。
- Rigor: 删除/降调超过证据的 causal/first/generalize 表述。
- Format: 统一小节/引用格式。

【Need to verify/fill】
- [citation needed] ...
```
