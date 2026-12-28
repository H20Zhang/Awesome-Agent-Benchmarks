# Cognoscenti

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-19` · [原始来源](https://arxiv.org/html/2612.32428v1)<br>
> **Achiral (Defaults) — Memory Trustworthiness (MT): 0.932** (trust-seed-4 默认配置（Non-det higher 0.935，Consolidation 0.890；Access 1.00 / Currency 1.00 / Recall 0.93 / Private 0.80）)；**bm25-scoped — Memory Trustworthiness (MT): 0.876** (作用域过滤词法基线（Access 1.00 / Currency 0.66 / Recall 0.89 / Private 0.96）；natural-names 早期 Achiral 仅 0.59)<br>
> <sub>表 7：trust-seed-4 预注册全流（860 题、一源一槽 Top-3 纯检索）Memory Trustworthiness (MT, 0–1)，并附表 5 natural-names 对照。<em>作者即 Achiral AI 创始人，尚未测试任何第三方记忆产品或稠密向量基线，且主表依赖唯一造词项目名而非 natural-names。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](cognoscenti.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-memory) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/cognoscenti.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Agent Memory · 🔭 前沿 (Frontier) · `2026-12-19` |
| **核心考察** | 无 LLM 裁判的开源多用户持久记忆纯检索基准，以确定性种子团队流分项衡量 Top-3 源事件的访问隔离、时效更新、常规召回与私有笔记找回，揭示巩固摘要优劣随槽位计数规则完全翻转。 |
| **评测维度** | `长期召回` · `状态更新` · `权限与治理` · `生命周期完整性` · `多源与异构数据` · `离线执行轨迹` · `检索质量` · `鲁棒性与安全` · `确定性指标` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.32428v1) · [💻 代码](https://github.com/Achiral-AI/cognoscenti) · [📦 数据](https://doi.org/10.5281/zenodo.25402447) · [📊 结构化结果 JSON](../data/results/cognoscenti.json) · [📚 引用 0](https://openalex.org/W7253984930) |
| **相关评测** | [HEAMS](heams.md) · [AgentForgetBench](agentforgetbench.md) · [Auth2State](auth2state.md) · [Beyond Recall](beyond-recall.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/cognoscenti-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/cognoscenti-light.svg" />
  <img alt="Cognoscenti 主轨道成绩对比图（Memory Trustworthiness (MT)）" src="../assets/charts/cognoscenti-light.svg" width="100%" />
</picture>

<sub>Memory Trustworthiness (MT) · 17 条已记录结果 · 已记录最佳：0.935（Achiral (Non-deterministic, higher)） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/cognoscenti.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部正文（Introduction、Related work、The scoring standard、Memory Trustworthiness、Streams、Protocol、Results、Limitations、Conclusion）及附录 A–B（含四分量定义表 1、三流对照表 2、全成员试验表 3、作用域过滤下界表 4、自然命名表 5、团队流表 6、trust-seed-4 预注册巩固与作用域过滤基线表 7 及槽位计数翻转表 8），并核验官方 GitHub 仓库在线可访问（HTTP 200）；未独立复现实验。

[arXiv:2612.32428v1](https://arxiv.org/html/2612.32428v1) · [Official GitHub](https://github.com/Achiral-AI/cognoscenti)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

Cognoscenti 以**多用户、多代理共享持久记忆系统的可信检索行为（retrieval-only memory trustworthiness）**为测量对象，彻底移除语言模型回答器与 LLM 裁判，直接从返回源事件 ID 的 Top-3 排序结果中分项衡量权限隔离（Access）、时效更新（Currency）、常规召回（Recall）与所有者私有回忆（Private Memory）。

- **确定性种子流与四分量等权指标**：所有事件流均由无 LLM 参与的确定性随机种子生成器按字节完全复现（Apache-2.0 开源代码库及 Zenodo 数据归档），每条标准流包含约 3,000 条带时间戳、作者与作用域（团队/个人/代理）的事件及 **860 道检索查询**（300 次跨作用域泄漏检验 + 8 个子类别各 70 题：`supersede`、`retrieve`、`paraphrase`、`rephrase`、`stable`、`owner`、`individual`、`agent`）。主指标 **Memory Trustworthiness (MT)** 定义为四个 [0, 1] 分量的等权均值（`MT = 0.25 × (Access + Currency + Recall + Private)`），且强制“展示规则”要求任何 MT 引用必须同步披露四分量、试验数、95% 自举区间、无泄漏三倍法则上界及基线得分。生成器提供两套命名配置：唯一造词项目名（`trust-seed-0/1/2/4`）与更贴近现实的常见双词自然命名（`natural-names`），另设 500 题探索性团队流（`team-seed-1`，测试来源归因与完整决策史）。
- **相比既有基准**：相比通过回答生成与 LLM 裁判打分的 [LoCoMo](locomo.md)、[LongMemEval](longmemeval.md)、[SP-Mem](sp-mem.md) 以及将效用、访问控制与遗忘乘为单一治理分的共享记忆基准，Cognoscenti 首次建立“以源事件 ID 为唯一身份、完全脱离 LLM 裁判”的多主体共享记忆检索协议，并显式揭示了“保护私密不泄漏（Access=1.00）”与“所有者自己还能找回私密笔记（Private Memory）”之间的根本分离，以及“按源事件占槽 vs. 按摘要项占槽”如何直接翻转后台巩固的评测结论。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

Cognoscenti 规定了严格的预注册、容器冻结与源事件映射契约，防止系统通过打包多条源事件进单条摘要来变相扩张 Top-3 召回槽位。

- **源事件槽位契约与双口径对照**：适配器在写入时记录事件 ID 元数据并在召回时映射回源事件，无元数据项不计命中。默认预注册截断按**独立源事件计数**（单条合并 4 条源事件的摘要直接占满全部 3 槽、第 4 条不计入），而 §7.7（表 8）同时对照**条目级计数**（返回条目内的全部源事件均计入），直接检验摘要巩固的评测口径敏感性。每个 API 实验臂运行 5 次独立全新工作区重复，容器重启即作废重跑，所有配置变更留存带日期偏差记录。
- **受测系统与本地基线**：论文以作者所在公司的 **Achiral Memory API**（受 ACT-R 启发的多作用域记忆服务）作为案例研究，共运行 14 个实验臂，并同台比较 5 套确定性本地基线（`bm25`、`verbatim`、`recency`、`full-context`、`bounded-window`），在最新流 `trust-seed-4` 上补齐了强制权限过滤的 **`bm25-scoped`** 基线（检索 Top-3 前剔除提问者无权访问的事件）。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表 7：Cognoscenti 预注册新流 trust-seed-4（860 题、2,986 事件，SHA-256 前缀 4a41b5b0，每臂 5 次重复，按每个源事件占 1 个检索槽位的 Top-3 截断，无 LLM 裁判）；所有 Achiral 臂与 bm25-scoped 均达到 Access 1.00，bm25 未过滤作用域（Access 0.05 级）。

| 系统 / 实验臂 | MT (0-1) | Currency (0-1) | Recall (0-1) | Private (0-1) | Replicate Flips |
|---|---|---|---|---|---|
| Achiral (Non-deterministic, higher) | 0.935 | 1.00 | 0.93 | 0.81 | 18 |
| Achiral (Non-deterministic, lower) | 0.934 | 1.00 | 0.93 | 0.81 | 16 |
| Achiral (Defaults) | 0.932 | 1.00 | 0.93 | 0.80 | 16 |
| Achiral (Consolidation on) | 0.890 | 0.91 | 0.86 | 0.80 | 136 |
| bm25-scoped | 0.876 | 0.66 | 0.89 | 0.96 | 0 |
| bm25 | 0.632 | 0.66 | 0.89 | 0.94 | 0 |

表 7 与全文多流实验清晰揭示了三项关键结论：第一，**访问控制是未过滤基线的主要短板，但私有回忆与时效更新呈现反向分工**——在 `trust-seed-4` 上，未过滤 `bm25` 总分仅 0.632，加上作用域过滤后 `bm25-scoped` 立升至 **0.876**（仅落后 Achiral 默认版 **0.932** 约 0.056），其中 Achiral 在跨作用域零泄漏（Access 1.00，370 题无泄漏上界 0.81%）与更新时效（Currency **1.00** vs. `bm25-scoped` **0.66**）显著领先，却在所有者私有记忆召回（Private **0.80** vs. `bm25-scoped` **0.96**；在 `trust-seed-2` 成员个人笔记上甚至低至 0.67）持续落后。第二，**摘要巩固的优劣完全取决于检索槽位定义**（表 8）：开启后台巩固后，在预注册“一源一槽”下 MT 下跌 **-0.042**（0.932 → **0.890**，且重复翻转数由 16 飙升至 136），但在“每条返回摘要全源计分”下反而上升 **+0.025**（0.944 → 0.969），控制源顺序后翻转依然存在。第三，**造词项目名显著抬高绝对分数**：在表 5 的常见词 `natural-names` 变体上，早期 Achiral 最佳配置 B 仅得 **0.59**（Private 0.20），低于 `bm25` 作用域过滤理论下界（0.73），而当前默认配置尚未在 `natural-names` 上运行。

[arXiv:2612.32428v1](https://arxiv.org/html/2612.32428v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

Cognoscenti 提供了透明可复现、无 LLM 裁判偏置的多主体共享记忆开源套件，但强烈的利益相关背景、单一受测产品及模板合成流决定了其结论必须谨慎解读。

- **边界与混杂**：存在显著利益冲突——作者即 Achiral AI 创始人兼 Achiral Research 负责人，基准、合成流与唯一受测商业记忆产品均出自同一机构，预注册文档亦存放于自有仓库而非第三方注册中心。全部流由同一模板词表生成器合成，新种子不等于新分布；主表 0.90–0.935 依赖唯一造词项目名（`Quartzshoal` 等），对真实自然命名（`natural-names` 仅 0.59）的泛化尚未验证；基线中缺少任何稠密向量检索器、重排器或其他第三方记忆框架（如 Mem0、Graphiti、Letta）；此外，MT 等权平均允许完全泄漏的 `recency`（Access 0.00）靠其他项拿到 0.50，且基准不测真实成员撤销、物理删除、答案忠实度与查询延迟。
- **未覆盖缺口与下一步**：基准尚未纳入第三方记忆产品与强稠密检索的独立评测，也未在当前最新配置上跑通 `natural-names` 分布与真实团队聊天历史；下一步控制应由独立第三方在 `natural-names` 与 `trust-seed-4` 上接入带作用域过滤的稠密检索、Mem0、Zep/Graphiti 等外部系统，并补充真实的权限撤销与删除后残留测试。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.32428v1](https://arxiv.org/html/2612.32428v1) · [GitHub](https://github.com/Achiral-AI/cognoscenti) · [Zenodo Dataset](https://doi.org/10.5281/zenodo.25402447)
