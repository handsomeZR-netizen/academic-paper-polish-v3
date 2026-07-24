# 09 · 包装深度教学：从"做了什么"到"为什么这改变了理解"

维度侧重：**framing + narrative**。

学术界的默认规则是：审稿人不会替你解释你的贡献。你写什么，他们就信什么；你没写的，就当不存在。包装不是造假——是把你真实做的东西，用审稿人最容易接受、最觉得有价值的方式讲出来。

## 导航

1. 底层逻辑；2. 贡献陈述；3. 标题工程；4. 摘要；5. 定位句式；6. 不理想结果；7. 视觉层；8. 自查；9. 常见失败；10. 输出格式。

---

## 1. 包装的底层逻辑

### 1.1 审稿人的阅读路径

```text
Title（3 秒）→ Abstract（30 秒）→ Figure 1 + Contributions（60 秒）→ 决定是否认真读
```

这意味着：**如果你的标题、摘要、贡献列表在前 2 分钟没有建立"值得发表"的印象，后面的 Method 和 Results 写得再好也没用。**

### 1.2 包装的三个层次

| 层次 | 做什么 | 错误做法 |
|---|---|---|
| **定位层** | 决定论文在领域地图里站在哪里 | 站在一个没人关心的角落 |
| **叙事层** | 决定用什么顺序让审稿人接受你的结论 | 按你做实验的时间顺序写 |
| **措辞层** | 决定每个句子传递的力度和边界 | 要么太弱（被低估），要么太强（被拒） |

### 1.3 核心原则

```text
好包装 = 真实贡献 × 最佳呈现角度
过度包装 = 虚假贡献 × 夸张呈现角度
包装不足 = 真实贡献 × 平庸呈现角度  ← 最常见但最亏的错误
```

---

## 2. 贡献陈述：不是列清单，是建逻辑链

### 2.1 为什么"我们做了 X，我们做了 Y，我们做了 Z"是坏写法

审稿人看到三条并列贡献，大脑会自动把它们当成三个独立的小贡献，而不是一条递进的逻辑链。

### 2.2 贡献的三层结构

```text
C1: 概念贡献（你发现了什么/提出了什么新视角）
    → "我们指出，现有方法在 X 场景下失效，因为 Y 假设不成立"

C2: 方法/设计贡献（你为此做了什么）
    → "基于这一观察，我们设计了 Z，它不依赖 Y 假设"

C3: 证据贡献（你证明了什么）
    → "在 A/B/C 上，Z 将 X 场景的性能从 [baseline] 提升到 [ours]"
```

注意：**C1 是最容易被省略但最重要的一个。** 没有 C1，C2 就成了"我们做了一件事"，读者不知道为什么要做这件事。

### 2.3 贡献写法对比

弱写法（并列清单）：

```latex
Our contributions are:
\begin{itemize}
    \item We propose a new attention mechanism.
    \item We design a multi-scale feature fusion module.
    \item We conduct extensive experiments on three datasets.
\end{itemize}
```

强写法（逻辑链）：

```latex
We make three contributions:
\begin{itemize}
    \item \textbf{A diagnosis:} We show that standard self-attention fails under [specific condition] because [mechanism]. This explains the performance ceiling observed in prior work.
    \item \textbf{A solution:} Based on this diagnosis, we propose [method], which replaces [component] with [new mechanism] to address [specific condition].
    \item \textbf{Evidence:} On [datasets], [method] closes [X\%] of the gap between existing approaches and [upper bound / oracle / human], while requiring [Y\%] fewer parameters than the previous best method.
\end{itemize}
```

关键差异：第一条不是"我们做了什么"，而是"我们发现了什么"——这让论文从"又一个方法"变成"一次诊断+处方"。

### 2.4 实证论文的贡献写法

```text
本研究做出三项贡献：

第一，在概念层面，本文将[机制 A]与[机制 B]在[场景]下分离，指出前人将二者混为一谈导致了[矛盾/空白]。

第二，在方法/设计层面，我们通过[设计特征]实现了对[机制 A]的独立操纵，使得[研究问题]可以被直接检验。

第三，在证据层面，我们在[N]名[对象]中发现[主结果]，为[理论/实践问题]提供了[什么层面的证据]。
```

### 2.5 贡献数量的策略

- **顶会/顶刊（6-8 页）**：2-3 条，每条都要"有诊断才有方案"。
- **博士论文/长文**：3-4 条，可以有一条 method/engineering 贡献。
- **短论文/workshop**：1-2 条，聚焦最核心的一个洞察。

"我们做了 extensive experiments"或"我们开源了代码"通常不单独列为贡献——它们是证据，不是贡献。除非你的 release 本身构成了领域基础设施（如 ImageNet、GLUE benchmark），那可以单列。

---

## 3. 标题工程学

### 3.1 标题的三个功能

```text
1. 告诉审稿人这篇论文在他的领域内（匹配审稿人池）
2. 告诉审稿人你的核心洞察是什么（决定是否继续读）
3. 让审稿人在三周后还能想起你的论文（可记忆性）
```

三条都重要，但大多数论文只做到了第一条。

### 3.2 冒号标题 vs 无冒号标题

| 类型 | 结构 | 何时用 | 例子 |
|---|---|---|---|
| 冒号型 | `[Brand Name]: [What it does]` | 方法论文，你想建立方法名认知 | `GraphCast: Learning Skillful Medium-Range Global Weather Forecasting` |
| 冒号型 | `[Problem]: [Solution angle]` | 你想突出问题和切入角度的匹配 | `When Self-Attention Fails: Diagnosing and Fixing Length Generalization in Transformers` |
| 无冒号型 | `[Doing X] via [Mechanism Y]` | 机制本身就是贡献 | `Learning to Reason with Reinforcement Learning from Process Rewards` |
| 无冒号型 | `[Finding] in [Context]` | 实证/观察论文，发现本身就是贡献 | `Counterexample-Guided Scratch Gameplay Improves Rule-Boundary Revision in Children` |

### 3.3 标题信息密度的平衡

太稀疏（审稿人不知道你做了什么）：

```text
A Study of Reading Comprehension
```

太密（审稿人读不完就放弃）：

```text
A Multi-Scale Hierarchical Attention-Based Gated Recurrent Graph Convolutional Network with Residual Connections and Layer Normalization for Aspect-Based Sentiment Analysis on Low-Resource Languages
```

恰好：让核心变量/任务 + 核心机制 + 核心结果对象都可见，但不塞技术细节：

```text
Gated Attention Networks for Aspect-Level Sentiment Classification
```

### 3.4 Venue 标题文化差异

| Venue 类型 | 偏好 | 注意事项 |
|---|---|---|
| Nature/Science | 生物学/物理问题驱动，标题像发现声明 | 不用方法名开头，用发现开头 |
| Nature 子刊 | 发现 + 方法，冒号常见 | "机制"和"现象"至少有一个在冒号前 |
| NeurIPS/ICML/ICLR | 方法名或问题驱动，技术感强 | 方法名可以单独成标题 |
| ACL/EMNLP | 任务+方法，或发现型 | 近年发现型标题增多 |
| CVPR/ICCV | 任务+方法，简短有力 | 标题通常 ≤ 12 词 |
| APA/教育/心理 | 变量关系可见，设计类型有时入题 | "Effect of X on Y: A Randomized Controlled Trial" |
| 医学 | Structured，PICO 元素常在标题 | 设计类型（RCT/cohort/meta-analysis）常入标题 |

### 3.5 标题的常见升级

| 原标题 | 升级后 | 升级手法 |
|---|---|---|
| `Using BERT for Sentiment Analysis` | `BERT Understands Sentiment, But Not Sarcasm: A Diagnosis and Fix` | 加诊断，加对比 | 
| `A New Approach to Graph Neural Networks` | `Beyond Message Passing: Graph Networks with Learned Structural Priors` | 指出超越什么，点出机制 |
| `Effect of Feedback Type on Learning` | `Counterexample Feedback, But Not Corrective Feedback, Transfers to Novel Problems` | 给具体发现，不是泛泛 effect |

---

## 4. 摘要说服弧线

### 4.1 摘要是压缩的审稿意见

好的摘要在 150-250 词内完成一次完整的"说服循环"：

```text
这个问题重要 → 现有方法/研究在某个具体点上不够 
→ 我们做了这个（正好针对那个点）→ 结果是这样（方向+数字）→ 这意味着什么
```

每一步之间的**逻辑张力**是关键。张力来自：

```text
重要但不够 → 不够所以我做 → 我做了所以有结果 → 有结果所以有意义
```

### 4.2 每步的包装要点

**Step 1: 背景句**
- 不要从宇宙起源开始。从**你的问题为什么现在需要被解决**开始。
- 可以用一个矛盾、一个趋势、一个数字、一个具体的失败场景。

弱：`Sentiment analysis is an important task in NLP.`
强：`Sentiment analysis systems achieve near-human accuracy on product reviews, yet their performance drops by 30–50% on sentences containing sarcasm.`

**Step 2: 缺口句**
- 最好的 gap 不是"没人做过"，而是"有人做过但做错了方向/混在了一起/忽略了一个关键变量"。
- 句式：`Existing approaches [do X], but they [fail at Y / cannot distinguish Z].`

弱：`Few studies have examined sarcasm in sentiment analysis.`
强：`Existing sarcasm detection methods rely on explicit cue words, leaving implicit sarcasm—which constitutes the majority of real-world cases—largely unsolved.`

**Step 3: 方法句**
- 给机制，不只给名称。审稿人需要知道"你的方法为什么能解决刚才说的那个 gap"。
- 一句话勾勒机制，不需要把架构全塞进去。

弱：`We propose SarcasBERT, a BERT-based model for sarcasm detection.`
强：`We propose to model sarcasm as a contrast between literal and intended meaning, operationalized through a dual-encoder that separately represents surface sentiment and pragmatic reversal cues.`

**Step 4: 结果句**
- 必须给方向和数字。预设主结果不显著或方向相反时也必须呈现；可再补一个明确标为次要/探索性的高信息量结果。
- CS/ML：给主指标 + 相对于 strongest baseline 的增益。
- 实证：给方向 + 效应量/CI。

弱：`Our model outperforms baselines.`
强：`SarcasBERT improves F1 on implicit sarcasm by 8.3 points over the strongest baseline, while maintaining parity on explicit cases.`

**Step 5: 结论句**
- 窄而具体。不要 "has important implications"，要 "suggests that [specific insight]".
- 如果方法有扩展到其他任务的潜力，可以点一下但不展开。

弱：`Our work has important implications for NLP.`
强：`These results suggest that modeling pragmatic contrast, rather than accumulating more labeled sarcasm examples, is the critical path forward for difficult cases of figurative language.`

### 4.3 摘要硬规则

- 摘要里的**每一个数字**都必须和 Results、表、图题一致。
- 摘要里的**每一个 claim**都必须能被正文中的 evidence 支撑。
- 不要在摘要里引用文献（除非目标期刊明确允许）。
- 不要在摘要里用缩写（除非领域内通用且你会定义它）。

---

## 5. 定位句式弹药库

以下句式按场景分类。它们的作用不是让你替换几个词，而是帮你**精确界定你与前任工作的关系**。

### 5.1 指出缺口（不贬低前人）

```text
Prior work has established [A]. However, these studies typically assume [B], leaving [C] unexamined.
While [approach X] has proven effective for [task A], its reliance on [assumption] limits its applicability to [task B].
Existing methods focus on [dimension 1]. What remains less understood is [dimension 2], which is central to [problem].
The literature converges on [finding], but the mechanism underlying this finding is still debated.
Studies of [X] in [context A] have yielded inconsistent results, possibly because [confound] has not been isolated.
```

### 5.2 定位你的方法/设计（相对于主流做法）

```text
In contrast to methods that [dominant assumption], our approach [key difference].
Whereas prior work treats [X] as [simplification], we model it as [your framing].
We depart from the standard [pipeline/design] by [specific change] that allows [capability].
Rather than [what others do], we [what you do differently].
Our method is orthogonal to [existing line of work] and can be combined with it.
The key distinction is that we [mechanism], whereas prior work [alternative mechanism].
```

### 5.3 描述结果（准确而有力度）

```text
On [dataset], [method] achieves [metric] of [value], a [X]% improvement over the strongest baseline.
The gain is most pronounced on [hard subset], where [method] outperforms [baseline] by [margin].
Ablation confirms that [component] accounts for [X]% of the total improvement.
The effect holds after controlling for [covariates], with an adjusted difference of [value] [CI].
The pattern replicates across [N] datasets / [N] robustness checks.
In [hardest setting], [method] closes [X]% of the gap between existing methods and [upper bound].
```

### 5.4 展示结果稳健（回应审稿人质疑）

```text
To test whether the advantage is driven by [confound], we [control/ablation] and find that the pattern holds.
The result is robust to [alternative metric / different split / different hyperparameter setting].
We observe the same directional pattern in [subgroup / out-of-distribution test / additional dataset].
A sensitivity analysis using [alternative model specification] yields consistent estimates.
```

### 5.5 与前任对话（Discussion 用）

```text
Our findings are consistent with [prior work] in showing [shared observation].
However, our results extend this work by demonstrating that [additional condition/mechanism/boundary].
The present findings differ from [prior study], potentially because [design/sample/context difference].
Our results offer one resolution to the conflicting findings of [study A] and [study B]: [mechanism].
Taken together with [prior work], these results suggest that [synthesis/narrative].
```

### 5.6 讨论局限（有边界但不自我贬低）

```text
A boundary condition of the present work is [limitation]. Within this constraint, [what still holds].
The present design isolates [X], but does not speak to [Y], which requires [different design].
We tested [mechanism] in [context]. Whether the mechanism operates similarly in [other context] is an empirical question for future work.
The sample was drawn from [population], which supports claims about [this population] but not [broader population].
Our evaluation covers [datasets/settings]; performance on [excluded settings] remains to be characterized.
```

### 5.7 含蓄地展示重要性（不过度但到位）

```text
These findings suggest that [narrow insight], which has implications for [broader area].
If the mechanism generalizes, it would imply that [downstream consequence].
The practical significance is that practitioners designing [X] should consider [Y].
This result challenges the assumption that [widely-held belief], at least in [context].
Our findings raise the possibility that [new hypothesis], which future work could test directly.
```

---

## 6. 不理想结果的诚实重定位

不是所有论文都有漂亮的 SOTA 提升或显著效应。以下策略用于在完整报告材料性结果的前提下，寻找仍被证据支持的价值。不得隐藏预设主结果、事后挑选指标/子组，或把探索性发现冒充确证性结论。

### 6.1 效应量小/不显著

**不要藏。** 审稿人最反感的就是摘要只报告次要显著结果而主结果不显著。正确做法：

```text
策略 1：换框架。不写 "X significantly improves Y"，写 "The evidence for X's effect on Y was [direction] but small, suggesting that [boundary condition / future direction]."
策略 2：在完整呈现主估计与不确定性后，可补充方向一致性；不得用多个次要结果稀释主结果。
策略 3：只有在转换规则预先确定、可核验且有领域依据时，才把效应量转成实际意义。
策略 4：把 null result 写成有信息量的发现。写 "The absence of a detectable effect of [X] on [Y] challenges the widely-held assumption that [X] drives [Y], and suggests that [alternative factor] may be the active ingredient."
```

### 6.2 SOTA 提升微弱

```text
策略 1：强调 trade-off 中的优势。 "While Method A achieves slightly higher accuracy, our method uses 40% fewer parameters and trains in half the time."
策略 2：聚焦子集。 "On the hardest 20% of cases (long sequences / rare classes / edge cases), our method outperforms all baselines by a clear margin."
策略 3：强调互补性。 "Our method and the strongest baseline make different types of errors, suggesting that combining them (ensemble) yields further gains."
策略 4：若 F1 / recall / calibration / fairness / robustness 本来就是有理论或实际意义的评价维度，可并列呈现；不得事后挑选唯一获胜指标并隐藏主指标。
策略 5：强调 sample efficiency。 "Our method reaches baseline-level performance with only 30% of the training data."
```

### 6.3 样本量小

```text
策略 1：准确报告样本量和精度；可以把研究定位为 proof-of-concept / initial demonstration，但不能用标签替代样本披露。
策略 2：同时报告效应量与不确定性；小样本下效应量本身也可能不稳定，不把它当成显著性的替代证明。
策略 3：可以强调设计强度，但 “adequate power” 必须有预先说明或可核验的 power/precision 分析支持。
策略 4：用 precision-based 框架。 "With N = [X], the study was powered to detect effects of d ≥ [Y], which is the range of practical interest in this literature."
策略 5：写清楚这是 initial evidence / proof-of-concept，并给出 future work 的具体方向。
```

### 6.4 与强 baseline 持平（没有超越）

```text
策略 1：强调 simplicity。 "Our method matches the performance of [complex SOTA] while being substantially simpler: [fewer lines / fewer parameters / less engineering]."
策略 2：强调可解释性。 "Unlike the black-box [SOTA], our method's decisions are directly interpretable because [mechanism]."
策略 3：只有实际评估了 tasks B/C，才能强调跨任务适用性；否则只写架构上可扩展，并明确尚未验证。
```

### 6.5 领域已被大量研究（创新空间小）

```text
策略 1：换角度。 "While X has been extensively studied as [frame A], its role as [frame B] has received little attention."
策略 2：聚焦边界条件。 "Most studies of X focus on [standard setting]. Here we test X under [ecologically valid / extreme / realistic] conditions."
策略 3：系统化。可写 "Rather than proposing a new method, we systematically compare [N existing methods] under [controlled conditions], revealing [finding]." 只有完成可复核的文献检索后才能写 first。
```

---

## 7. 视觉层包装

### 7.1 审稿人扫描路径

```text
Title → Abstract → 扫 Figure 1 → 扫 Contributions bullet → 扫 Results 主表 → 决定是否深读
```

这意味着：

- **Figure 1 是第二重要的东西，仅次于标题。** 好的 Figure 1 让审稿人在 30 秒内理解"问题是什么、为什么难、你的方案是什么"。
- **贡献列表的加粗关键词**是审稿人眼睛的锚点。
- **主表的最优结果必须用粗体标注**，且在表注中说明。

### 7.2 Figure 1 的设计检查

- 是否在 30 秒内可理解？
- 是否展示了 (a) 问题/挑战 → (b) 你的方法核心 idea → (c) 效果预览？
- 是否有 caption 解释，而不仅仅是 label？
- 字体是否在论文缩小到 A4 双栏时仍可读？

### 7.3 文本层的视觉优化

```latex
% 贡献列表：加粗关键词
\begin{itemize}
    \item \textbf{A diagnosis:} We show that ...
    \item \textbf{A solution:} Based on this diagnosis, we propose ...
    \item \textbf{Evidence:} On three benchmarks, our method ...
\end{itemize}
```

```text
% 段落开头用信息密度高的主题句
不要：In this section, we describe the experimental setup.
要：We evaluate [method] on [N] datasets spanning [diversity description], comparing against [M] baselines that represent [categories].
```

---

## 8. 包装自查清单

提交前逐条检查：

- [ ] 标题：10 秒内是否看得出核心问题/任务、方法/机制、结果对象？
- [ ] 摘要第一步是否从具体问题/矛盾/数字切入，而非"X is important"？
- [ ] 摘要是否给了方向和数字，而非 "we investigate"？
- [ ] 贡献列表是否有逻辑递进（诊断→方法→证据），而非并列清单？
- [ ] 贡献列表的每条是否都能在正文中找到对应的 gap、method、result？
- [ ] Figure 1 是否在讲一个完整故事，而非单独一张架构图？
- [ ] Introduction 的 gap 是否是具体限制而非 "few studies"？
- [ ] 每个 "our method outperforms" 后面是否跟了具体数字和 strongest baseline 名称？
- [ ] Discussion 是否和具体前人文做了对话（一致/扩展/不同），而非泛泛 "consistent with prior work"？
- [ ] 局限是否对应具体边界条件 + future work，而非 "sample size small"？
- [ ] 所有 claim 的措辞是否匹配证据力度（suggest/consistent with ≠ prove/establish）？
- [ ] 主表最优结果是否粗体标注？
- [ ] 所有 [fill] 是否在提交前填好了？
- [ ] References 中是否有悬空引用或重复条目？
- [ ] 交叉引用（Section/Table/Figure/Equation）是否全部解析？

---

## 9. 常见包装失败

### 失败类型 1：把自己包装成另一个人

如果你做的是 empirical study，不要用 CS theory paper 的包装方式（大量定义、引理、推导）。如果你做的是 system paper，不要写成 algorithm paper。

### 失败类型 2：贡献和正文对不上

Introduction 里写了 3 条贡献。Method 里第 2 条贡献的核心 module 没有被 ablation 验证。Discussion 里第 1 条贡献没有被解释意义。→ 用 Claim-Evidence Matrix 对齐。

### 失败类型 3：摘要和结论互相矛盾

摘要说 "We show that X improves Y"。结论说 "More research is needed to establish whether X improves Y"。→ 统一措辞。

### 失败类型 4：gap 写了但后面没有闭环

Introduction 说 "现有方法无法处理长序列"。Results 没有单独报告长序列上的性能。→ 要么补实验，要么降调 gap。

### 失败类型 5：图很好看，但 caption 不自足

审稿人先看图再看 caption。如果 caption 没有解释图的 takeaway，审稿人不会帮你想。

---

## 10. 可替换输出格式

当用户请求包装优化时：

```text
【包装诊断】
- 当前定位：[一句话描述论文现在的定位]
- 建议定位：[更锋利的定位]
- 当前最强证据：[主结果/主发现]
- 建议包装策略：[概述 1-3 条核心策略]

【Revised Title】
...

【Revised Abstract】
...

【Revised Contribution Statement】
...

【Figure 1 Narrative 建议】
...

【包装 Change Log】
- Positioning: ...
- Narrative arc: ...
- Wording upgrades: ...
- Visual packaging: ...

【需要用户确认】
- ...
```
