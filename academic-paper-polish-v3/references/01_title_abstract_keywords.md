# 01 · Title / Abstract / Keywords

维度侧重：**framing + format + rigor**。

标题、摘要、关键词不是“论文开头的装饰”，而是审稿人判断是否值得继续读的第一道门。

## 导航

1. Title；2. Abstract；3. Keywords；4. 可替换输出格式。

---

## 1. Title：标题是第一句贡献陈述

### 好标题要回答

```text
研究什么对象/任务？
用什么机制/方法/设计？
影响什么结果/变量？
在哪个场景或人群中？
```

### 实证 / RCT 模板

```text
[Intervention / Mechanism] Improves [Outcome] in [Population]: A [Design] Study

或

Testing the Effect of [IV/Mechanism] on [DV] in [Population]: Evidence from [Design]
```

例：

```text
Counterexample-Guided Scratch Gameplay Improves Rule-Boundary Revision in Children: A Randomized Controlled Trial
```

### CS / ML 模板

```text
[Method Name]: [Core Mechanism] for [Task]
[Task] via [Mechanism]: [Method Name]
[Problem] with [Key Idea]
```

### 文献综述 / 理论论文模板

```text
Rethinking [Concept]: A [Framework/Review] of [Field/Problem]
[Phenomenon] in [Context]: Integrating [Theory A] and [Theory B]
```

### 常见失败

- 太空：`A Study of Learning Outcomes`
- 太散：标题塞满平台、样本、量表、程序、技术细节。
- 只说工具，不说改变：`Using Scratch to Teach Programming`
- 结果越界：标题写 causal effect，但设计只是相关研究。

---

## 2. Abstract：摘要是整篇论文的压缩审判材料

摘要不是小故事，而是用最少句子完成一次完整说服。

### 实证 / RCT 五步

```text
1. Background: X matters because Y.
2. Objective / Gap: However, it remains unclear whether A improves B in C.
3. Method: We conducted [design] with [N/population], comparing [condition] with [control], using [primary outcome].
4. Results: Compared with [control], [condition] showed [direction + key statistic/effect].
5. Conclusion: These findings suggest [narrow takeaway] and have implications for [specific field/practice].
```

### CS / ML 五步

```text
1. Existing approaches for [task] rely on [dominant approach].
2. They struggle with [specific limitation].
3. We propose [method], which [one-sentence mechanism].
4. On [datasets/settings], [method] achieves [main result] while [secondary advantage].
5. These results show [bounded takeaway].
```

### 摘要硬规则

- 词数默认 150–250 词；用户给了 venue 限制则严格遵守（很多期刊 ≤ 250，会议 ≤ 200）。超限时优先压缩背景句，绝不删结果数字。
- 必须给主结果；不要只写 “we investigate / we explore”。
- 预设主结果不显著或方向相反时也必须呈现；可补充次要/探索性发现，但要明确其层级。
- 方法句要包含设计、样本/数据、关键程序或工具。
- 结果句要给方向和核心数字；若数字缺失，用 `[fill]`。
- 结论句要窄而准，不超过数据。
- 摘要里的数字必须与 Results、表、图题一致。
- 故事化 hook 可以放 introduction，不要占摘要第一句。

### 摘要常用结构，不一定显式加小标题

多数期刊/会议要求连续段落；医学或部分期刊可能要求 structured abstract。若用户给了目标 venue，遵守 venue。

---

## 3. Keywords：关键词是检索入口

默认 3–5 个，按以下顺序：

```text
领域 → 研究对象/任务 → 方法/机制 → 结果变量/核心指标
```

### 实证例子

```text
educational game; Scratch programming; counterexample feedback; rule-boundary revision; transfer learning
```

### CS/ML 例子

```text
sequence modeling; self-attention; Transformer; machine translation
```

### 避免

- 近义词重复占位：`Scratch; block-based programming; visual programming environment` 不要全放。
- 过泛：`education; learning; artificial intelligence` 除非目标数据库需要。
- 词性排序：关键词不是语法展示，优先服务检索。

---

## 4. 可替换输出格式

```text
【Revised Title】
...

【Revised Abstract】
...

【Keywords】
...

【Change Log】
- Framing: ...
- Narrative: ...
- Rigor: ...
- Format: ...

【Need to verify/fill】
- [fill] ...
```
