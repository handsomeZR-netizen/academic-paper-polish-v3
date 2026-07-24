# 08 · 可直接粘贴的分章节调用提示词

这些提示词用于把本 skill 分模块调用。原则：**一次只改一章，输出可替换文本，缺数字/引用不编造。**

## 导航

0. 全文诊断；1–7. 分章节修改；8. 审稿返修；9. 语言润色；10. L3 故事重构；11. 投稿质量评分。

---

## 0. 全文诊断 / Claim–Evidence Matrix

```text
请使用 academic-paper-polish-v3 的 00_story_and_claim_matrix 与 12_publication_conference 模块，先不要润色语言。
请诊断这篇论文的主线、claim-evidence 对齐和投稿风险。

目标体例/venue：【填：APA / IEEE / ACM / ACL / NeurIPS / Elsevier / 不确定】
论文类型：【填：社科实证 / RCT / CS-ML / 文献综述 / 不确定】

请输出：
1. 一句话 takeaway；
2. Claim–Evidence Matrix；
3. 当前最大 5 个断点；
4. 推荐修改顺序；
5. 哪些 claim 需要降调，哪些证据需要补。

【全文或主要章节】
<粘贴这里>
```

---

## 1. 标题 / 摘要 / 关键词

```text
请使用 academic-paper-polish-v3 的 01_title_abstract_keywords 模块。
目标体例：【填】。
请选择最高必要修改层级（L1/L2/L3），并对下面的标题、摘要、关键词进行修改：
- 标题要让审稿人 10 秒内看出变量/任务、方法/机制、结果对象；
- 摘要按 背景→缺口/目的→方法→结果→结论 重排；
- 必须保留所有已有真实数字，不编造新数字；
- 缺失统计/结果数字用 [fill]；
- keywords 3–5 个，按领域→对象/任务→方法/机制→结果变量排列。

输出：
1. Revised Title；
2. Revised Abstract；
3. Keywords；
4. ≤6 条 change log；
5. 需回填/核对项。

【当前标题/摘要/关键词】
<粘贴这里>
```

---

## 2. Introduction

```text
请使用 academic-paper-polish-v3 的 02_introduction 模块，并参考 00_story_and_claim_matrix 与 12_publication_conference。
目标体例：【填】。
请选择最高必要修改层级（L1/L2/L3），并对下面 Introduction 进行修改：
- 开头只保留具体背景、变量/任务现状、选题必要性；
- 文献压成 2–3 类路线，不做文献清单；
- gap 要具体，不要只写 few studies；
- 研究目的/机制/假设/贡献放到文献缺口之后自然出现；
- 贡献 2–4 条即可，不强制 3 条；
- 不新增不可核验引用，缺引用标 [citation needed]；
- 不夸大 first/causal/generalize。

输出：
1. 改后的完整 Introduction；
2. ≤8 条 change log；
3. 需补引用或与方法/结果核对项。

【当前 Introduction】
<粘贴这里>
```

---

## 3. Related Work

```text
请使用 academic-paper-polish-v3 的 03_related_work 模块。
目标体例：【填】。
请选择最高必要修改层级（L1/L2/L3），并对下面 Related Work / Literature Review 进行修改：
- 按 3–4 个有意义的研究路线组织；
- 每类写清：研究什么→代表发现/方法→价值→与本文相关的局限→过渡；
- 不写成第二个 Introduction；
- 方法/实验细节移出；
- 结尾加定位段：known→unknown→present work；
- 沿用已有真实引用，不杜撰文献。

输出：
1. 改后的完整 Related Work；
2. ≤8 条 change log；
3. 需补真实代表文献处。

【当前 Related Work】
<粘贴这里>
```

---

## 4. Method / Experimental Setup

```text
请使用 academic-paper-polish-v3 的 04_method 模块。
目标体例：【填：社科实证/RCT 或 CS-ML】。
请选择最高必要修改层级（L1/L2/L3），并对下面 Method / Experimental Setup 进行修改：
- 合并重复设计/程序/干预说明；
- 按目标体例重组标准子节；
- 写清设计、样本/数据、变量/指标、程序、分析/评估方式；
- 实证论文补 IV/DV/协变量/软件版本/缺失值/敏感性理由；
- CS-ML 补 problem setup、method 直觉、datasets、baselines、metrics、implementation；
- 不新增实验、不编造数字；
- 编号、表图引用同步。

输出：
1. 改后的完整 Method / Experimental Setup；
2. ≤8 条 change log；
3. 需回填的数字、版本、程序细节、交叉引用问题。

【当前 Method / Experimental Setup】
<粘贴这里>
```

---

## 5. Results

```text
请使用 academic-paper-polish-v3 的 05_results_reporting 与 12_publication_conference 模块。
目标体例：【填】。
请选择最高必要修改层级（L1/L2/L3），并对下面 Results 进行修改：
- 主结果前置，探索性结果后移；
- 每个“有效/更优/无差异/支持假设”必须有对应证据；
- 实证论文补 model/test 的 IV、DV、协变量、效应量、CI、精确 p 值脚手架；
- CS-ML 补主表叙述、均值±std/多次运行、消融、公平比较、效率边界；
- 缺数字用 [fill]，绝不编造；
- 过程变量只写 process evidence，不写 causal mediation；
- 统一表图编号、统计/数学符号。

输出：
1. 改后的完整 Results；
2. ≤8 条 change log；
3. 所有 [fill] 列表；
4. 任何 claim 降调说明。

【当前 Results】
<粘贴这里>
```

---

## 6. Discussion / Conclusion

```text
请使用 academic-paper-polish-v3 的 06_discussion_conclusion 模块，并参考 00_story_and_claim_matrix 与 12_publication_conference。
目标体例：【填】。
请选择最高必要修改层级（L1/L2/L3），并对下面 Discussion / Conclusion 进行修改：
- 开头先概括主发现，不复读 p 值；
- 与前人研究对话：一致、不同、扩展在哪里；
- 解释结果合理性，但不要写“必然性”；
- 意义写具体，不要空泛 important implications；
- 局限写成 boundary condition，每条局限对应未来工作；
- 降调 prove/mediate/generalize/first 等越界表述；
- Conclusion 窄而准，不引入新结果。

输出：
1. 改后的完整 Discussion / Conclusion；
2. ≤8 条 change log；
3. 需补真实文献处；
4. 已降调的 claim 列表。

【当前 Discussion / Conclusion】
<粘贴这里>
```

---

## 7. Formatting / References

```text
请使用 academic-paper-polish-v3 的 07_formatting_references 模块。
目标体例：【填：APA 7 / IEEE / ACM / ACL / NeurIPS / Elsevier / 其他】。
请对下面文本做纯格式统一：
- 不改内容、不改数字、不改文献真实元数据；
- 统一标题层级、统计/数学符号、表题/图题、交叉引用；
- references 按目标体例整理；
- 缺字段标 [verify]，不要猜；
- 列出悬空引用、重复文献、编号问题。

输出：
1. Formatting Fix List；
2. 改后的文本/References；
3. Reference Issues to Verify；
4. Cross-reference Issues。

【需要统一格式的内容】
<粘贴这里>
```

---

## 8. 审稿意见回应 / 返修

```text
请使用 academic-paper-polish-v3 的 10_reviewer_response 模块，并参考 00_story_and_claim_matrix 与 12_publication_conference。
目标 venue：【填】。返修轮次：【填：first revision / second / rebuttal】。

请处理下面的审稿意见：
- 先做意见分诊（A 必须改 / B 可改 / C 有理由不改 / D 无法满足）；
- 逐条回应，逐字引用原意见，回应按"确认→行动→定位"结构；
- 给出对应的正文修改文本（可替换粘贴）；
- 需要补做的分析用报告脚手架 + [fill]，绝不编造数字；
- C/D 类给出礼貌坚持/诚实说明的措辞与替代证据；
- 最后列出 claim 降调同步检查项（摘要/引言/讨论）。

输出：
1. 意见分诊表；
2. 完整 Response Letter；
3. 正文同步修改文本；
4. 待回填 [fill] 与待确认项。

【审稿意见】
<粘贴这里>

【相关正文章节（可选）】
<粘贴这里>
```

---

## 9. 句子级语言润色

```text
请使用 academic-paper-polish-v3 的 11_language_polish 模块。
稿件语言：【英文/中文】。目标体例：【填，影响语态与统计符号】。
请对下面文本做纯句子级润色，不改结构、不改数字、不改 claim 方向：
- 扫描中式英语高频模式（空开头、more and more、can 滥用、which 长尾、名词化）；
- 按 IMRAD 规范统一时态（方法/结果过去时，指表图与结论现在时）；
- 校准 hedging：同一 claim 在摘要/结果/讨论力度一致，不双重弱化；
- 删冗余短语，弱动词改强动词，连续超长句拆分；
- 保留作者术语与合理个人风格。

输出：
1. 改后全文（可直接替换，LaTeX 进 LaTeX 出）；
2. 按问题类型合并的 change log（≤8 条，标注处数）；
3. 含义有歧义、需作者确认的句子列表。

【待润色文本】
<粘贴这里>
```

---

## 10. L3 故事重构

```text
请使用 academic-paper-polish-v3 的 00_story_and_claim_matrix 与 12_publication_conference 模块。
不要忠于原作者预设的故事；只忠于现有设计、数据和结果。

请：
1. 冻结不可改变的事实；
2. 提出最多三个仍被证据支持的候选故事；
3. 用重要性、直接证据、独特性、材料性反证、跨章节一致性筛选；
4. 选择最佳 Publication Thesis；
5. 重建 Claim–Evidence Matrix；
6. 重排贡献与实验；
7. 重写标题、摘要、引言开场和结论；
8. 明确任何必须保留的不利/空结果与边界。

不得通过隐藏预设主结果、挑选指标或事后发明比较轴制造优势。

【论文材料】
<粘贴这里>
```

---

## 11. 投稿质量评分

```text
请使用 academic-paper-polish-v3 的 13_quality_gate 模块，对下面稿件做证据化评分。
每个扣分必须引用具体句子、表图、缺失项或跨章节不一致。

输出：
1. 硬失败；
2. 100 分分项评分；
3. 前三个剩余风险；
4. 投稿级 / 强稿待修 / 需结构性修改 / 需重构或补证据；
5. 最小修复动作。

【稿件】
<粘贴这里>
```
