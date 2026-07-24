# 05 · Results and Reporting

维度侧重：**rigor + framing**。

Results 的任务不是把所有分析都倒出来，而是**用证据逐条回答 Introduction 提出的问题**。

## 导航

1. 不造数字；2. 结果顺序与实验职责；3. 社科/RCT；4. CS/ML；5. 表图文字；6. 输出格式。

---

## 1. 最高红线：补脚手架，不造数字

结果数字必须来自真实分析或实验。

禁止凭空生成：
- t/F/χ²/z/β/B/SE/p/CI；
- effect size；
- accuracy/F1/AUC/BLEU/ROUGE/mAP；
- mean/std；
- sample size；
- ablation 分数。

统一处理：

```text
已有数字 → 保留并统一格式
缺失数字 → [fill]
需要补检验 → 插入报告脚手架 + [fill]
```

例：

```text
The intervention group outperformed the control group, t([fill]) = [fill], p = [fill], Hedges' g = [fill], 95% CI [[fill], [fill]].
```

CS/ML：

```text
Across five runs, the model achieved [fill] ± [fill] on [metric], outperforming [baseline] by [fill] points.
```

---

## 2. 结果组织顺序

优先顺序：

```text
Manipulation / implementation checks, if needed
→ Primary outcome / main result
→ Secondary outcomes / additional metrics
→ Ablation / robustness / sensitivity
→ Exploratory or process analyses
```

主结果要最显眼。不要让探索性结果抢走主结论。

### 2.1 按证据职责筛选实验

每个实验必须主要承担至少一种职责：验证核心有效性、验证关键机制、证明目标场景价值、排除合理替代解释、检验稳健性、刻画边界。不能承担任何职责的实验应删除、压缩或移入补充材料。

结果不按“先做了什么”排序，而按论证顺序排序：

```text
最直接主证据 → 机制/消融 → 目标场景 → 稳健性/替代解释 → 边界/探索性结果
```

预设主结果即使不显著或方向相反也必须可见。不得用更好看的次要指标、子组或数据集替代它。

---

## 3. 社科实证 / RCT 报告要点

### 3.1 Baseline / Participant Flow

- participant flow 报告招募、随机、排除、分析人数。
- baseline characteristics 通常描述性报告。
- 若有实质性不平衡，说明如何通过协变量调整或敏感性分析处理。
- 若审稿/目标期刊要求 baseline t/χ²，加入脚手架，但不要把它写成随机化成功的唯一依据。

### 3.2 Manipulation / Fidelity Checks

凡是正文说“两组不同/相同/匹配”，都要有证据。

例：

```text
The two conditions did not differ in task duration, t([fill]) = [fill], p = [fill], suggesting comparable exposure time.
```

若没有差异检验，写 `[fill]`，不要直接宣称 matched。

### 3.3 Primary and Secondary Outcomes

报告格式：

```text
For [outcome], the [condition] group showed [direction] relative to [control], [test/model result], effect size = [fill], 95% CI [fill].
```

写清：
- DV；
- IV；
- covariates；
- model/test；
- effect size and CI；
- exact p value。

### 3.4 Regression / ANCOVA / Mixed Models

模型表前必须解释：

```text
This model tested whether [IV] predicted [DV] after adjusting for [covariates].
```

表中统一：
- β = standardized coefficient；
- B = unstandardized coefficient；
- SE = standard error；
- CI = confidence interval；
- p = italic lowercase p。

### 3.5 Process Variables

过程变量可用来支持机制解释，但不能直接说 causal mediation，除非设计和分析支持。

稳健写法：

```text
These behavioral indicators are consistent with the proposed mechanism, but they should be interpreted as process evidence rather than causal mediation.
```

---

## 4. CS / ML 报告要点

### 4.1 Main Table

主表应最先回答核心 claim。

必须写清：
- 数据集；
- 指标；
- 最优/次优标注；
- 是否多次运行；
- baseline 来源；
- 指标方向。

### 4.2 Ablation

每个 claimed module 至少有一个 ablation 或分析支撑。

坏写法：

```text
The attention gate is useful.
```

好写法：

```text
Removing the attention gate reduced [metric] from [fill] to [fill], suggesting that the gate contributes to [specific capability].
```

### 4.3 Robustness / Generalization

不要因一个额外数据集就写 broad generalization。可写：

```text
The pattern was consistent across the evaluated datasets.
```

而不是：

```text
The method generalizes to all domains.
```

### 4.4 Efficiency

只有报告了时间、参数量、FLOPs、显存或吞吐，才能写 efficient。

没有明确效率优势时，写：

```text
The method offers a competitive performance–complexity trade-off.
```

---

## 5. 表图文字

表题/图题必须自足：读者不看正文也能知道表/图展示什么。

表图题模板：

```text
Table X
[Outcome/Metric] by [Condition/Model] on [Dataset/Time Point]
```

```text
Figure X. Participant flow from recruitment to final analysis.
```

---

## 6. 可替换输出格式

```text
【Revised Results】
<完整可替换正文或 LaTeX 代码块>

【Change Log】
- Rigor: 为主结果补 IV/DV/covariate/model 说明。
- Framing: 将主结果前置，探索性分析后移。
- Narrative: 结果顺序与 H1/H2/C1/C2 对齐。
- Format: 统一 β/B/SE/p/CI 与表图编号。

【Need to verify/fill】
- t([fill]) = [fill], p = [fill]
- Hedges' g = [fill]
- baseline imbalance handling: [fill]
```
