# 00 · Story Spine 与 Claim–Evidence Matrix

本模块先于所有章节。它解决一个核心问题：**论文到底想让审稿人相信什么？**

如果这一点不清楚，后面越润色越像“漂亮但空”的稿件。

## 导航

1. 一句话 Takeaway；2. Claim–Evidence Matrix；3. 故事线骨架；4. 包装的正确姿势；5. 输出模板。

---

## 1. 一句话 Takeaway

先写一句全篇最核心的结论。它会反复出现在标题、摘要结尾、引言末、讨论开头。

### 实证 / RCT 模板

```text
本研究用 [design] 检验 [intervention/mechanism/IV] 是否改善 [outcome/DV]，
在 [population/context] 中发现 [main result]，说明 [narrow implication]。
```

### CS / ML 模板

```text
针对 [task/problem] 中的 [specific gap]，我们提出 [method]，其核心是 [mechanism]，
在 [datasets/settings] 上取得 [main result]，说明 [bounded takeaway]。
```

### 文献综述 / 理论论文模板

```text
本文整合 [field A] 与 [field B] 的研究，指出 [conceptual gap]，并提出 [framework/argument]，
以解释 [phenomenon] 并指导 [future research/practice]。
```

要求：
- 句子必须能被现有方法和结果支撑。
- 不写“首次”“突破性”“广泛适用”，除非有证据和文献检索支持。
- 不把机制、因果、泛化写得超过设计能力。

---

## 2. Claim–Evidence Matrix

每篇稿件都先建立下面这张表。若某格填不出来，说明论文有断点。

| Claim / Contribution | Intro Gap | Method Design | Result Evidence | Discussion Meaning | Boundary / Limitation |
|---|---|---|---|---|---|
| C1 | 文献中缺什么？ | 哪个设计/模块检验它？ | 哪个表/图/统计支持？ | 它相对前人推进了什么？ | 适用边界是什么？ |
| C2 | ... | ... | ... | ... | ... |
| C3 | ... | ... | ... | ... | ... |

### 使用规则

- 实证论文：每个 hypothesis / research question 至少对应一个 measure、一个 analysis、一个 result、一个 discussion 段落。
- CS/ML 论文：每个 contribution 至少对应一个 method component、一个 main/ablation result、一个定位句。
- 若有 method component 没有结果回应，要么补实验，要么降级为 implementation detail。
- 若有 result 没有在引言设问，也没有在讨论解释，要么补前后呼应，要么移入 appendix。
- 若有 limitation 会推翻核心 claim，必须在 discussion 中正面处理，而不是轻轻带过。

---

## 3. 故事线骨架

全文应按下面的逻辑推进：

```text
Problem importance
→ Existing work and its real limitation
→ Your idea/mechanism
→ How the method operationalizes the idea
→ Evidence that the idea works
→ What this means, and where it stops
```

### 每一章承担的职责

- **Title**：压缩贡献，让变量/任务与结果对象可见。
- **Abstract**：用最少句子完成一次完整说服。
- **Introduction**：从背景自然走到 gap，再自然走到研究目的/贡献。
- **Related Work**：把前人分成脉络，说明本文站在哪里。
- **Method**：证明你的设计正好能回答问题。
- **Results**：逐条回答，不抢跑讨论。
- **Discussion**：解释结果为什么合理、和前人如何对话、意味着什么、边界是什么。

---

## 4. 包装的正确姿势

包装不是夸大，而是**把真实价值放到正确位置**。学术界的默认规则：你写什么，审稿人就信什么；你没写的，就当不存在。论文写得好不好，常常不是贡献大小的问题，而是贡献有没有被放在审稿人第一眼能看到的位置。

### 核心句式

```text
Whereas prior work has treated X as ..., we focus on Y as ...
Existing studies establish A, but they do not isolate B.
Our contribution is not to show that X matters in general, but to identify when and how Y changes Z.
These findings extend prior work by showing ... under ... conditions.
```

### 降调句式

```text
These results suggest ...
The pattern is consistent with ...
One plausible explanation is ...
Within the present setting, ...
This evidence supports ..., but does not establish ...
```

### 禁用句式，除非证据极强

```text
This proves that ...
This is the first study to ...
The method universally generalizes to ...
The mechanism mediates the effect ...
Our model significantly outperforms all existing methods ...
```

**详细的包装工程技法见 `references/09_packaging_deep_dive.md`：贡献三层结构、标题工程学、摘要说服弧线、40+ 定位句式弹药库、弱势论文的诚实包装策略、视觉层包装。**

---

## 5. 输出模板

当用户给全文或多章时，先输出：

```text
【一句话 takeaway】
...

【Claim–Evidence Matrix】
| Claim | Gap | Method | Evidence | Meaning | Boundary |
|---|---|---|---|---|---|
...

【主要断点】
1. ...
2. ...

【建议修改顺序】
1. Method
2. Results
3. Abstract / Introduction
4. Related Work
5. Discussion
6. Formatting
```

然后再分章节给可替换文本。
