# 04 · Method / Experimental Setup

维度侧重：**rigor + narrative**。

方法章的目标是证明：你的研究设计或方法实现，确实能够回答 Introduction 提出的问题。

## 导航

1. 总原则；2. 社科/RCT；3. CS/ML；4. 表与图；5. 输出格式。

---

## 1. 总原则

Method 不是流水账，也不是统计/算法教材。它应回答：

```text
研究对象/数据是什么？
核心操纵/方法是什么？
为什么这样设计？
变量/指标如何定义？
别人如何复现？
```

每个方法细节都应服务于一个 claim、hypothesis 或 contribution。

---

## 2. 社科实证 / 教育 / 心理 / RCT 结构

建议结构：

```text
Method
  Participants and Power / Precision
  Design and Procedure
  Materials / Intervention and Control
  Measures
  Data Analysis
  Transparency / Ethics / Availability
```

### 2.1 Participants and Power / Precision

写清：
- 招募来源；
- 纳入/排除标准；
- 随机化前人数、最终有效样本、流失；
- 基本人口学信息；
- 样本量依据：power analysis、precision analysis、资源限制、或探索性说明。

不要倒着写：先 power 再 participants 会不自然。常用顺序：

```text
We recruited ...
Participants were eligible if ...
After exclusions, the final analytic sample included ...
The target sample size was determined by ...
```

### 2.2 Design and Procedure

写清：
- 设计类型：between-subjects / within-subjects / mixed / RCT / quasi-experiment；
- 组别与条件；
- 随机化方法、分配隐藏、盲法，如适用；
- 程序时间线；
- 两组共有元素和唯一差异；
- CONSORT flow diagram 或 participant flow，如适用。

关键句式：

```text
The study used a [design] with [condition] as the between-subjects factor and [outcome] as the primary outcome.
```

```text
The two conditions were identical except for [the manipulated component], allowing us to isolate [mechanism].
```

### 2.3 Materials / Intervention and Control

写清：
- 材料、任务、平台、刺激；
- 干预和对照分别做什么；
- active control 是否匹配时长、难度、界面、反馈量；
- 干预 fidelity / implementation checks。

不要把设计细节散落在 Introduction、Intervention Design、Procedure 多处重复。合并到本节。

### 2.4 Measures

按主次组织：

```text
Primary Outcome
Secondary Outcomes
Process / Behavioral Measures
Manipulation / Fidelity Checks
Covariates
```

写清每个指标：
- 测量内容；
- 题项/任务数量；
- 评分方式；
- 分数范围；
- 信度/一致性，如适用；
- 谁评分、是否盲评。

过程变量只能叫 process / behavioral indicators。除非有正式中介设计与分析，不写 mediation mechanism。

### 2.5 Data Analysis

写做法，不写统计教科书。

必须包含：
- 软件与版本；
- 每个研究问题/假设对应的模型或检验；
- IV、DV、协变量；
- 缺失值处理；
- 多重比较策略，如适用；
- 效应量与置信区间；
- 敏感性分析的理由。

例：

```text
Analyses were conducted in R [fill]. For the primary outcome, we fitted an ANCOVA model with posttest score as the dependent variable, condition as the independent variable, and pretest score as a covariate. We report adjusted mean differences, 95% confidence intervals, and effect sizes.
```

### 2.6 RCT 基线报告提醒

随机试验的 baseline table 通常以描述统计呈现，并关注有实际意义的不平衡；不要把 baseline significance testing 当成通用硬要求。若目标期刊、导师或审稿意见明确要求 t/χ²，可补充，但要避免把随机化后基线差异检验解释成“随机化成功/失败”的核心证据。

更稳写法：

```text
Baseline characteristics were summarized descriptively by group. Any substantively meaningful imbalance was addressed through prespecified covariate adjustment or sensitivity analyses.
```

---

## 3. CS / ML 方法与实验设置结构

建议结构：

```text
Problem Setup / Preliminaries
Method / Architecture
Training Objective / Algorithm
Experimental Setup
  Datasets
  Baselines
  Metrics
  Implementation Details
  Evaluation Protocol
```

### 3.1 Problem Setup / Preliminaries

写清：
- 输入、输出、任务定义；
- 记号；
- 假设；
- 评价目标。

不要在公式里首次出现未定义变量。

### 3.2 Method / Architecture

结构：

```text
high-level idea → module 1 → module 2 → objective/training → complexity/implementation notes
```

每个模块都要回答：
- 为什么需要它？
- 它解决前文哪个 limitation？
- 它如何与公式/算法对应？
- 后面哪个 ablation 验证它？

### 3.3 Experimental Setup

写清：
- 数据集来源、划分、统计量；
- baselines：复现还是引用原文？参数是否公平？
- metrics：定义、方向、是否越高越好；
- implementation：硬件、库版本、随机种子、训练轮数、batch size、learning rate、early stopping；
- evaluation：多次运行、均值±标准差、显著性检验，如适用。

---

## 4. 表 vs 图

- 流程、机制链、系统架构、实验流程：优先图。
- 变量定义、指标、超参、数据统计：优先表。
- 不要为了“高级感”强行把精确数值表改成图。

若需要图代码：使用 matplotlib，存到 `Fig/`，文件名与 `\includegraphics` 一致；不要用大块文本框遮挡数据。

---

## 5. 可替换输出格式

```text
【Revised Method / Experimental Setup】
<完整可替换正文或 LaTeX 代码块>

【Change Log】
- Narrative: 将分散的 intervention/procedure 合并到 Design and Procedure。
- Rigor: 补 IV/DV/协变量、软件版本、缺失值处理、敏感性理由。
- Framing: 突出唯一操纵差异，以支撑机制 claim。
- Format: 重排标题层级与交叉引用。

【Need to verify/fill】
- R version: [fill]
- Randomization details: [fill]
- Missing data handling: [fill]
```
