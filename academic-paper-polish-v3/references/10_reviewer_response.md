# 10 · 审稿意见回应与返修（Response to Reviewers / Rebuttal / Revision）

维度侧重：**rigor + framing + narrative**。

返修不是辩论赛，目标只有一个：**让 AE/编辑和审稿人在最短时间内确认"该改的都改了，没改的有充分理由"。**

返修同时产出两个东西，缺一不可：
1. Response letter（逐条回应）；
2. 修改后的正文（与回应一一对应）。

只写回应不改正文，或只改正文不写清改在哪，都是返修被拒的常见原因。

## 导航

1. 意见分诊；2. 逐条回应；3. 语气；4. 诚信红线；5. 整体模板；6. 正文同步；7. 输出模板；8. Cover Letter。

---

## 1. 第一步：意见分诊

把所有意见拆成原子条目（一个 R2-C3 里可能藏着三个问题），逐条归入四类：

| 类别 | 判断标准 | 处理策略 |
|---|---|---|
| A 必须改 | 指出真实错误、缺失报告、越界 claim | 完全照改，正文 + 回应都体现 |
| B 可改可不改 | 合理偏好、锦上添花 | 默认照改（成本低、姿态好），除非与其他意见冲突 |
| C 有理由不改 | 超出范围、与设计冲突、审稿人误解 | 礼貌坚持 + 给证据 + 通常仍在正文做小幅澄清 |
| D 无法满足 | 要求补做不可行的实验/数据 | 诚实说明限制，给替代证据（敏感性分析、文献支持、加入 limitations） |

分诊规则：
- 审稿人"误解"大概率说明正文没写清楚——C 类几乎总是伴随正文澄清，而不是纯反驳。
- 多个审稿人指向同一问题 → 自动升级为 A 类。
- 与编辑意见冲突时，以编辑为准，并在回应中说明取舍。
- 要求“所有数据集/所有指标/所有模型”的意见先拆成其真正关切（覆盖性、公平性、外部效度或遗漏强 baseline）；不要机械接受不可穷尽的范围，同时要缩窄任何超出现有证据的泛化 claim。

---

## 2. 逐条回应的标准结构

每条回应三段式：**确认 → 行动 → 定位**。

```text
Comment R1-C2: [原文逐字引用审稿意见]

Response: We thank the reviewer for this point. [一句确认其合理性或澄清误解的事实]
[做了什么修改 / 为什么不改 + 证据]
[改在哪里：Section X, page Y, lines Z–W；引用修改后的关键句]
```

要求：
- 审稿意见**逐字引用**，不要转述（转述容易被认为偷换问题）。
- 修改位置必须精确到节/页/行，并粘贴修改后的关键句（用引号或排版区分），让审稿人不用翻稿就能核对。
- 一条意见一条回应，不合并、不跳过；表面重复的意见也分别回应并交叉引用（"Please also see our response to R2-C1"）。

---

## 3. 语气与措辞

### 通用确认句式

```text
We thank the reviewer for this insightful comment.
We agree that this point needed clarification.
The reviewer raises an important concern about ...
We appreciate the opportunity to clarify ...
```

### 礼貌坚持（C 类）句式

```text
We respectfully note that ... [事实/文献/数据]
While we agree that X would be valuable, our design targets Y because ...
We believe this concern stems from an ambiguity in our original wording; we have revised Section X to clarify that ...
Prior work [refs] adopts the same setting; we have made this explicit in Section X.
```

### 无法满足（D 类）句式

```text
We agree that [requested experiment] would strengthen the paper. Unfortunately, [具体不可行原因：数据不可得/伦理限制/算力周期]. As a partial remedy, we have added [替代证据], and we now acknowledge this limitation explicitly in Section X.
```

### 禁用

- 防御性/对抗性语气：`The reviewer is wrong`、`As clearly stated in the paper`（暗示审稿人没读）。
- 空泛回应：`We have revised the paper accordingly`（不说改了什么、改在哪）。
- 过度感谢与自我贬低堆砌：每条一句感谢即可。
- 假装修改：回应里说改了，正文没改。

---

## 4. 红线：不编造

- 不编造"补做的实验/分析"的数字。审稿人要求补实验且用户未提供新结果时，输出报告脚手架 + `[fill]`，并明确告知用户：**这些数字必须来自真实补做的分析**。
- 不虚构"我们已在 Section X 修改"——只有正文真正同步修改了才能这么写。若用户只要 response letter，需在待办清单中列出每条对应的正文修改义务。
- 不在回应里承诺未来才做的事当作已完成。

---

## 5. Response Letter 整体模板

```text
Dear Editor and Reviewers,

We thank the editor and reviewers for their constructive comments. We have revised the manuscript accordingly. Major changes include: (1) ...; (2) ...; (3) .... All changes are highlighted in [blue/track changes] in the revised manuscript. Point-by-point responses follow.

---
Reviewer 1

Comment R1-C1: "..."
Response: ...

---
Reviewer 2
...
```

开头总结段只列 3–5 个**最大的结构性修改**，让编辑 30 秒内看到诚意与工作量；细节留给逐条回应。

---

## 6. 与正文的同步检查

返修后必须重过一遍 claim–evidence matrix（模块 00）：

- 降调过的 claim：摘要、引言、讨论是否同步降调？（最常见漏网：摘要还是旧 claim）
- 补的分析/数据：方法、结果、表图编号、交叉引用是否同步？
- 新增 limitation：是否与 discussion 的意义陈述冲突？
- 多条意见的修改是否互相打架（R1 要求展开、R2 要求压缩同一节）？若冲突，在两条回应中都说明权衡方案。

---

## 7. 输出模板

```text
【意见分诊表】
| 编号 | 意见摘要 | 类别 A/B/C/D | 处理策略 |
|---|---|---|---|

【Response Letter】
（完整可用文本，逐条回应）

【正文同步修改】
（每处给可替换文本，或明确标注"待用户补真实结果：[fill]"）

【待用户确认/回填】
1. 需要真实补做的分析及其 [fill] 位置
2. 坚持不改的条目（C/D 类）是否同意该策略
3. 页码/行号需按最终排版校准
```

---

## 8. 附：Cover Letter（首次投稿 / 返修信首页）

用户常顺带需要 cover letter。原则：短（半页内）、不复述摘要、点明 fit 与新颖性即可，语气与 response letter 一致。

```text
Dear Editor(s),

We are pleased to submit our manuscript, "[Title]," for consideration in [Journal/Venue].

[2–3 句：研究做了什么 + 主发现 + 为什么重要——用与摘要不同的措辞，更口语化的一句话版本。]

This work fits [Journal] because [1 句：与期刊范围/近期主题的具体关联]。

We confirm that this manuscript is original, not under consideration elsewhere, and approved by all authors. [按需补充：伦理审批号、数据可用性、利益冲突、推荐/回避审稿人。]

Sincerely,
[Corresponding author]
```

注意：
- 不在 cover letter 里夸大（"groundbreaking"），编辑每天看几十封。
- 期刊有 cover letter 模板要求时以期刊为准，标注 `[verify journal requirements]`。
