# DocLayout-MM-RAG Bench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-23` · [原始来源](https://arxiv.org/html/2612.38955v1)<br>
> **ColQwen2 (Rendered page) — SCov@10: 0.827** (12 套配置最高（CSR@10 0.763，RQ3 准确率 87.24% vs Oracle 92.82%）)；**Dense Qwen3 (Element stream) — SCov@10: 0.788** (文本检索最高（CSR@10 0.710），高于全部结构元数据与 Qwen3-VL 变体（0.751–0.773）)<br>
> <sub>表9：DocLayout-MM-RAG Bench 全部 1,559 道集合级问答（80 份报告、25,760 参考元素，预设深度 k=10），主指标支撑覆盖率 SCov@10（0–1）。<em>固定 k=10 未配平整页图像与元素块的词元/上下文开销，语料仅覆盖两类企业报告且 RQ1 预测版面未传入 RQ2/RQ3。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](doclayout-mm-rag-bench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-rag) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/doclayout-mm-rag-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | RAG / Agentic Retrieval · 🔭 前沿 (Frontier) · `2026-12-23` |
| **核心考察** | 基于持久化元素级溯源的多模态文档 RAG 基准（80 份企业报告、1,849 渲染页、25,760 精修元素、1,559 题），分轨诊断版面表示（预测元素结构深度跌至 28.7–31.3%）、集合级支撑检索（ColQwen2 0.827 SCov@10）与受控生成（87.24% vs Oracle 92.82%）。 |
| **评测维度** | `相关性与召回` · `多模态检索` · `语料状态与反馈` · `文档与语料库` · `回答质量` · `检索质量` · `确定性指标` · `LLM Judge` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.38955v1) · [📦 数据](https://doi.org/10.5281/zenodo.25562830) · [📊 结构化结果 JSON](../data/results/doclayout-mm-rag-bench.json) · [📚 引用 0](https://openalex.org/W7254252365) |
| **相关评测** | [MC-Search](mc-search.md) · [EnterpriseSaga](enterprisesaga.md) · [Snapshot Compatibility Audit](snapshot-compatibility-audit.md) · [MuDABench](mudabench.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/doclayout-mm-rag-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/doclayout-mm-rag-bench-light.svg" />
  <img alt="DocLayout-MM-RAG Bench 主轨道成绩对比图（SCov@10）" src="../assets/charts/doclayout-mm-rag-bench-light.svg" width="100%" />
</picture>

<sub>SCov@10 · 31 条已记录结果 · 1 个骨干模型 · 已记录最佳：0.827 SCov@10（ColQwen2 (Rendered page) / ColQwen2） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/doclayout-mm-rag-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部 7 节正文（含相关基准对比表 1、数据集构成表 2、RQ1 指标表 3、RQ3 证据条件表 4、RQ1 定位与类型表 5、支持定位召回表 6、阅读顺序表 7、结构深度恢复表 8、RQ2 全集支撑证据检索表 9 与 RQ3 固定生成器回答表 10，以及第 6.3 节范围与限制讨论），并核验 Zenodo v1.0.0 数据集 DOI 在线可访问；未独立复现实验。

[arXiv:2612.38955v1](https://arxiv.org/html/2612.38955v1) · [Zenodo v1.0.0 Dataset](https://doi.org/10.5281/zenodo.25562830)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

DocLayout-MM-RAG Bench 的测量对象是**可视化结构文档 RAG 流水线中“文档版面表示—支撑证据检索—受控答案生成”三阶段的持久化元素级溯源保真度**，专门用于诊断结构化企业文档里问题相关证据究竟在哪个环节被保留、召回、传递或丢失，而不把三者混成单一黑盒总分。

- **双家族企业报告语料与元素级持久化溯源**：全集包含 **80 份视觉结构化企业报告**（50 份年报 Annual Reports + 30 份专业服务报告 Professional Services）、**1,849 个渲染页面、25,760 个经两阶段人工复核精修的参考版面元素**以及 **1,559 道带持久化元素支撑标识的配对问答**（868 简答、378 判断、313 长答，同时提供文档内与全集级两种提问形式，表 2）。每道题的答案都锚定在非空参考元素集合上，使得不同粒度的外部系统（单元素、元素流、章节层级窗口、多模态元素切片或整页渲染图像）都能经持久化溯源投影回同一套参考证据基准。
- **三条独立诊断轨道**：**RQ1（文档结构表示）**分四维评测 6 套版面检测器与排序/层级构造器——空间定位 BBox-F1@0.50（最高 86.0%/89.3%，表 5）、类型 Macro-F1（最高 65.0%/59.9%）、阅读顺序 Kendall's τ（LLM 排序最高 0.973/0.997，表 7）与结构深度准确率（表 8 揭示 LLM 层级预测在参考元素上达 73.7%/91.2%，但切到预测版面元素即断崖跌至 **28.7%/31.3%**！）；**RQ2（集合级支撑证据检索）**在全部 80 文档混合池上以预设深度 `k=10` 报告主指标支持覆盖率 `SCov@10`、完整支撑召回 `CSR@10` 与 `MRR`（表 9）；**RQ3（受控证据生成）**在固定生成器下把 5 种检索输出直接转为上下文，与无证据对照和参考支撑 Oracle 并列检验下游语义准确率（表 10）。
- **相比既有基准**：相比仅测版面解析的 Comp-HRDoc / MPDocBench-Parse、仅测无层级多模态检索问答的 [VisDocAgentBench](visdocagentbench.md) / [CrossModalQA](crossmodalqa.md) / [T²-RAGBench](t2-ragbench.md) 或聚焦图像退化的 [Degradis](degradis.md)，DocLayout-MM-RAG Bench 首次用持久化元素 ID 打通版面结构四维评测、跨粒度集合级检索与受控生成（表 1），实现“检索时覆盖率”与“送入上下文保留率（SupSCov）”的精确对账。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

DocLayout-MM-RAG Bench 严格分轨报告 RQ1、RQ2、RQ3，并通过固定文本窗口、固定下游生成器与双端参考对照（No-evidence vs. Oracle）控制主要比较条件。

- **RQ2 检索配置与上下文口径**：表 9 在 80 份报告合并语料池上比较四大检索家族共 12 套配置：扁平文本（`BM25` 与 `Dense Qwen3` 分别测试单元素 vs 2,000 字符/400 重叠元素流）、结构感知（`Dense + structure metadata` 二级章节与层级重叠）、元素派生多模态（`Qwen3-VL` 纯文本、表格转文本与图文表联合）及整页检索（`Dense Qwen3` 页文本、`ColPali` 与 `ColQwen2` 完整渲染页延迟交互）。作者明确强调：固定 `k=10` 是固定排序输出位预算，而非等词元或等上下文成本比较（10 张整页图像所含源信息量远大于 10 个独立元素）。
- **RQ3 固定生成器与裁判控制**：表 10 固定单一生成模型 `gemini-3.8-flash` 与解码配置，在无证据对照（22.19%，允许参数知识）、五类检索条件（74.86%–87.24%）与参考支撑 Oracle（92.82%，SupSCov=1.0000）上评估全部 1,559 题；判断题优先用确定性规则判定，其余由盲评裁判 `gpt-5.6-luna`（仅见问题、参考答案与生成回答，不接触原文、图像或来源条件）判定语义一致性。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表9：DocLayout-MM-RAG Bench 全部 80 份企业报告（1,849 渲染页、25,760 人工精修参考元素、1,559 道集合级问答）在预设主深度 k=10 下的集合级支撑证据检索结果；通过持久化元素级溯源将任意检索单元映射回参考支撑集，报告 MRR、SCov@1、SCov@5、主指标 SCov@10 与完整支撑召回 CSR@10（均为 0–1 范围）。

| 检索配置 | MRR | SCov@1 | SCov@5 | SCov@10 | CSR@10 |
|---|---|---|---|---|---|
| ColQwen2 (Rendered page) | 0.648 | 0.446 | 0.722 | 0.827 | 0.763 |
| Dense Qwen3 (Element stream) | 0.562 | 0.327 | 0.652 | 0.788 | 0.710 |
| Qwen3-VL text only (Hierarchical overlap) | 0.552 | 0.329 | 0.640 | 0.773 | 0.686 |
| Dense + structure metadata (Hierarchical overlap) | 0.555 | 0.323 | 0.644 | 0.769 | 0.681 |
| Qwen3-VL table-as-text (Hierarchical overlap) | 0.549 | 0.324 | 0.635 | 0.764 | 0.670 |
| Dense + structure metadata (Section level 2) | 0.542 | 0.309 | 0.637 | 0.761 | 0.670 |
| Qwen3-VL combined (Hierarchical overlap) | 0.536 | 0.313 | 0.628 | 0.751 | 0.661 |
| ColPali (Rendered page) | 0.559 | 0.320 | 0.597 | 0.726 | 0.664 |
| Dense Qwen3 text (Page) | 0.480 | 0.266 | 0.572 | 0.700 | 0.611 |
| BM25 (Element stream) | 0.502 | 0.306 | 0.566 | 0.675 | 0.592 |
| Dense Qwen3 (Single element) | 0.315 | 0.159 | 0.309 | 0.374 | 0.287 |
| BM25 (Single element) | 0.209 | 0.106 | 0.175 | 0.222 | 0.149 |

表 9 与表 10 揭示了三项关键经验结论。第一，**检索单元粒度决定成败，而结构元数据与元素切片多模态并未稳定胜过扁平元素流**：从单元素改为 2,000 字符元素流使 BM25 的 `SCov@10` 从 0.222 跃升至 0.675、Dense Qwen3 从 0.374 跃升至 **0.788**（`CSR@10` 0.710）；但受测的结构元数据方案（0.761–0.769）与 Qwen3-VL 层级多模态方案（0.751–0.773）均未超过扁平 `Dense Qwen3` 元素流。第二，**整页视觉延迟交互领先但未达完全覆盖**：`ColQwen2` 取得最高 `SCov@10` **0.827** 与 `CSR@10` **0.763**（领先 `ColPali` 0.726 与页文本 `Dense Qwen3` 0.700），但仍有近四分之一问题未能召回完整参考证据集。第三，**下游回答精度与上下文留存证据单调一致且存在非检索余隙**：表 10 中五类检索条件的 `SupSCov` 排序与 `gemini-3.8-flash` 回答准确率完全同序——`Direct page image (ColQwen2)` **87.24%**（SupSCov 0.8267）> `Dense element stream` 82.23%（0.7884）> `Dense hierarchical overlap` 81.85%（0.7686）> `Multimodal hierarchical` 81.01%（0.7516）> `Lexical element stream` 74.86%（0.6753）>> `No evidence` 22.19%，且距 `Reference-support oracle` **92.82%** 仍有 5.58 个百分点差距（即使直供全部参考支撑，仍有 7.18% 回答不匹配参考答案）。

[arXiv:2612.38955v1](https://arxiv.org/html/2612.38955v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

DocLayout-MM-RAG Bench 提供了罕见的三轨持久化元素溯源基准，但语料来源窄化、固定排序位预算与阶段解耦设计仍构成清晰边界。

- **边界与混杂**：语料仅含两类企业报告（且 30 份专业服务报告全部来自单一出版机构），不代表学术论文、表单或扫描古籍等广义文档；人工精修版面属于两阶段质检参考而非独立双标仲裁真值，原文未报告独立标注员间一致性（IAA），且每题只标注了一组充分参考支撑集而非所有语义等价证据集；主实验以 `k=10` 固定条目数对比不同粒度单元，未对整页图像与元素流做等词元/等显存预算配平；RQ1 预测版面（其中 LLM 结构深度在预测元素上崩塌至 28.7%–31.3%）未直接向下传播至 RQ2/RQ3 检索与生成主实验；RQ3 仅使用单一托管版 `gemini-3.8-flash`（无不可变供应商修订号）与单裁判 `gpt-5.6-luna`。
- **未覆盖缺口与下一步**：尚未覆盖多语种文档、重度扫描噪声与手写批注、交互式多轮文档探索代理及端到端延迟/显存成本核算；下一步控制应将 RQ1 自动解析版面端到端传播至 RQ2/RQ3 以因果测量解析误差的下游传递，并在等词元/等延迟预算下对比重排器、多模态视觉检索器与开源生成器。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.38955v1](https://arxiv.org/html/2612.38955v1) · [Zenodo v1.0.0 Dataset](https://doi.org/10.5281/zenodo.25562830)
