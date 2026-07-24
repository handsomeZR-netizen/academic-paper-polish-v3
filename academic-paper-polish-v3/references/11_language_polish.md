# 11 · 句子级语言润色（Academic English Line Editing）

维度侧重：**rigor + format（句子层）**。

本模块处理结构以下的层面：句子、用词、时态、语态、衔接。前提：**结构问题先于语言问题**。如果段落逻辑断裂，先用 02–06 修结构，再进本模块；否则是在打磨注定要重写的句子。

红线不变：语言润色绝不改变事实内容——不改数字、不改方向词（increase/decrease）、不改 claim 强度（除非越界需降调并在 change log 标注）。

## 导航

1. 中式英语模式；2. 紧致化；3. 时态与语态；4. Hedging；5. 句长；6. 工作方式；7. 输出格式。

---

## 1. 中文作者英文稿高频问题清单

逐句扫描时优先检查这些模式：

| 问题模式 | 原句 | 改后 |
|---|---|---|
| 万能空开头 | With the development of technology, ... | 删除，直接进入具体现象 |
| "more and more" | More and more researchers focus on X. | Growing attention has been paid to X. / X has attracted increasing attention. |
| "the research/the experiment" 指代不明 | The research shows that ... | This study shows that ... / Our results show that ... |
| 主观强断言 | Obviously / Apparently, X is better. | 删副词，给证据：X outperformed Y (Table 2). |
| respectively 滥用 | A, B, and C were 1, 2, and 3, respectively, while D, E... | 拆句或改表格；一句最多一个 respectively |
| 冠词缺失/冗余 | (the) accuracy of (the) model improved | 可数单数名词必带限定词；泛指不可数不加 the |
| which 长尾从句 | ..., which means that ..., which leads to ... | 拆成两句；第二句用 This + 具体名词开头 |
| 动词弱化 | We make an analysis of / carry out an investigation of | We analyze / investigate |
| "can" 滥用 | The method can improve performance. | The method improves performance.（已验证的事实不用 can） |
| 中式因果连接 | Because ..., so ... | 只保留一个连接词 |
| "besides/what's more" 口语衔接 | Besides, ... / What's more, ... | Moreover / In addition / Furthermore |
| 名词堆叠 | student learning outcome improvement effect | the effect of X on students' learning outcomes |

---

## 2. 通用学术英语紧致化

### 2.1 删冗余

```text
in order to → to
due to the fact that → because
a large number of → many
it is worth noting that → notably（或直接删）
conduct an experiment to examine → examine ... experimentally / test
the results of the experiment showed → the experiment showed / we found
in the present study, we ... (每段反复出现) → 保留首次，其余删
```

### 2.2 名词化改回动词

```text
弱：The implementation of the intervention was carried out by teachers.
强：Teachers implemented the intervention.

弱：There was a significant improvement in performance.
强：Performance improved significantly (B = ..., p = ...).
```

### 2.3 主题句前移、旧信息→新信息

每句的开头放读者已知信息（上一句提过的概念），句尾放新信息。段落首句必须是信息密度高的主题句，而不是 "In this section, we describe..."。

---

## 3. 时态规范（IMRAD 默认）

| 位置 | 时态 | 例 |
|---|---|---|
| 引言：普遍事实/现状 | 现在时 | Sarcasm remains difficult for sentiment models. |
| 引言/综述：具体前人研究 | 过去时或现在完成 | Smith (2020) found ... / Prior work has shown ... |
| 方法、结果（本研究做过的事） | 过去时 | Participants completed ... / The model achieved ... |
| 指向本文表图、结论性陈述 | 现在时 | Table 2 shows ... / These results suggest ... |
| 讨论：解释与意义 | 现在时为主 | One plausible explanation is ... |

最常见错误：Results 用现在时叙述实验动作（The intervention group performs better → performed）；引言把已有共识写成过去时。

### 语态

默认能用主动就用主动（We fitted an ANCOVA model）。被动保留给两类场景：动作执行者不重要（Data were collected via ...）或目标 venue 体例偏好被动（部分医学/工程期刊）。全文语态策略要一致。

---

## 4. Hedging 校准：每个动词都有力度档位

```text
强（仅限设计支持因果 + 主结果明确）：demonstrate, show, establish
中（默认档）：indicate, find, reveal
弱（探索性/间接证据）：suggest, point to, be consistent with
推测（讨论中的解释）：may, might, one plausible explanation is
```

校准规则：
- 同一个 claim 在摘要、结果、讨论中的力度档位必须一致（最常见漏网：摘要 show，讨论 suggest）。
- 不要双重弱化：`may possibly suggest` → `may suggest` 或 `suggests`。
- 不要弱化已确证的事实：方法描述、数据统计不需要 hedge。
- 升档需要证据，降档不需要理由——拿不准就降一档。

---

## 5. 句长与节奏

- 平均句长目标 15–25 词；连续三句超过 30 词必拆。
- 拆长句优先级：分号/破折号处断开 → which 从句独立成句 → 列举改 (a)(b)(c) 或 itemize。
- 一句只做一件事：背景归背景句，结果归结果句，不要在一句里同时给方法+结果+解释。

---

## 6. 工作方式

1. 先按第 1–5 节扫描，归类问题；不逐句标注鸡毛蒜皮，集中修系统性模式。
2. 输出**改后全文**（可直接替换），不是修改建议列表。
3. 同类问题在 change log 合并报告一次（例："统一 12 处 'can + verb' 为直接陈述"），不逐条罗列。
4. 保留作者的术语选择和合理的个人风格；润色不等于换成另一个人的文风。
5. 中文稿件同理：删"随着……的发展"式空开头、"了"字句堆叠、"进行了……的研究"名词化，对应套用上述原则。

---

## 7. 可替换输出格式

```text
【Revised Text】
<改后全文，LaTeX 进 LaTeX 出>

【Change Log】（按问题类型合并，≤8 条）
- 时态：Results 全节统一为过去时（14 处）。
- 紧致化：删除冗余短语 in order to / due to the fact that 等（9 处）。
- Hedging：摘要 demonstrate 与讨论 suggest 不一致，统一为 indicate。
- 衔接：3 处 which 长尾从句拆分。

【未改动但建议作者确认】
- 句子 X 的含义有歧义（A 解读 vs B 解读），按 A 修改，请确认。
```
