# EnterpriseSaga

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-10-20` · [原始来源](https://arxiv.org/html/2612.25235v1)<br>
> **Bash Agent (GPT-5.6-terra) + GPT-6.1-sol reader — Combined Score (%): 45.85%** (7 套系统最高（Corr 47.10%，Comp 58.19%，Recall@20 48.20%；远低于金标 96.17%）)；**GPT-6.1-sol agent — Combined Score (%): 43.60%** (次席且多跳领先（45.13%），但综合题降至 29.55% 被 Hybrid+Reranker（43.97%）反超)<br>
> <sub>表1：EnterpriseSaga 全语料 966 题（12 系统 809,170 文件 / 1.213B 词元，GPT-6.1-sol 裁判），组合分 Combined Score (%)。<em>语料与题目均由 GPT-5.6 合成且主阅读器/主裁判为同族 GPT-6.1-sol；Bash Agent 与检索管线计算预算相差近 50 倍。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](enterprisesaga.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-rag) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/enterprisesaga.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | RAG / Agentic Retrieval · 🔭 前沿 (Frontier) · `2026-10-20` |
| **核心考察** | 十亿词元级演进企业知识 RAG 基准（1.213B 词元、12 套系统 809,170 份导出文件、18 个月历史、966 道 Open/Blind 题），揭示全语料主分上限仅 45.85%（远低于金标 96.17%）及多跳与综合题型间的剧烈排名反转。 |
| **评测维度** | `相关性与召回` · `推理密集检索` · `迭代式搜索` · `语料状态与反馈` · `文档与语料库` · `多源与异构数据` · `回答质量` · `检索质量` · `效率与成本` · `确定性指标` · `LLM Judge` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.25235v1) · [🏆 榜单](https://enterprisesaga-leaderboard.onrender.com/) · [📊 结构化结果 JSON](../data/results/enterprisesaga.json) · [📚 引用 0](https://openalex.org/W7252632228) |
| **相关评测** | [MC-Search](mc-search.md) · [UniCoRn](unicorn.md) · [Bright-Pro](bright-pro.md) · [DeepResearch Bench II](deepresearch-bench-ii.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/enterprisesaga-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/enterprisesaga-light.svg" />
  <img alt="EnterpriseSaga 主轨道成绩对比图（Combined Score (%)）" src="../assets/charts/enterprisesaga-light.svg" width="100%" />
</picture>

<sub>Combined Score (%) · 21 条已记录结果 · 3 个骨干模型 · 已记录最佳：45.85%（Bash Agent + GPT-6.1-sol reader / GPT-5.6 Terra） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/enterprisesaga.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部 6 节正文与附录 A–E（含全语料主结果表 1、多跳 vs 综合题族表 2、读者-裁判敏感性表 3、企业档案与 12 系统语料盘点表 A1–A18、Open/Blind 划分表 A19、资源消耗表 A20、拒答覆盖表 A21 及附录 C.3 100 题人工修订审计），并核验官方在线排行榜页面可访问；未独立复现实验。

[arXiv:2612.25235v1](https://arxiv.org/html/2612.25235v1) · [Official Leaderboard](https://enterprisesaga-leaderboard.onrender.com/)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

EnterpriseSaga 的核心测量对象是**十亿词元级演进企业知识语料中的跨系统多跳证据关联、综合汇总与业务边界消歧能力**——考察检索与搜索代理能否在参与者、术语和活动高度重叠的 18 个月企业历史里，追踪更新后的有效状态、覆盖全部责任子事实，并区分相似但不属于目标业务范围的干扰文档。

- **粗到细企业仿真与 12 系统十亿词元语料**：围绕虚构 B2B SaaS 企业 Clearpath（1,000 增至 1,086 名员工、17 个部门、91 支团队、84 个项目、321 个子项目、22 起公司级事件与 50,003 个日常运营片段，表 A1–A9），在 18 个月时间线上导出横跨 **12 套企业系统共 809,170 份文件、12.13 亿（1.213B）词元**的完整语料（表 A18：Google Workspace 446,521 份 / 628.7M 词元、Email 163,093 份、Jira 72,397 份 / 333.2M 词元、Confluence 29,946 份、Slack 24,461 份 / 144.5M 词元、Salesforce 24,186 份、GitHub 14,507 份，以及 Clearpath 应用、IAM、Datadog、HRIS、Amplitude）。局部语料还实施问题条件化增强，围绕真实支撑文件注入参与者和术语重叠的近邻干扰业务活动。
- **966 题双分集与组合评分**：全集含 **966 题**（802 多跳、143 综合、21 单文件），划分为公开参考集 **580 Open** 与隐藏盲测集 **386 Blind**（表 A19）。答案质量拆分为二元正确率（`Corr.`）与参考子事实覆盖率（`Comp.`，全集平均每题 5.50 个子事实、综合题高达 15.31 个，表 A17），主指标 `Combined Score` 定义为逐题 `Corr. × Comp.` 的均值，并配对记录最终入选 20 文件中的充分支撑集召回率 `Recall@20`。
- **相比既有基准**：相比规模较小的单公司企业检索基准 [EnterpriseRAG-Bench](enterpriserag-bench.md)（500 题、约 3.7M 段落）、面向通用网页独立大语料的 [BrowseComp-Plus_CM](browsecomp-plus-cm.md) 以及代码仓或长程壳层基准 [LongHarness Bench](longharness.md) 与 [Agent Retrieval Bench](agent-retrieval-bench.md)，EnterpriseSaga 将连贯多系统企业语料推进至 1.213B 词元、80.9 万文件，并通过固定 966 题下的 52 组背景扩容实验直接量化“语料背景膨胀对检索与代理的持续压制”，同时暴露多跳与综合两类题型间的显著系统排名反转。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

EnterpriseSaga 同步对比四套传统/混合检索管线、一套壳层代理与两套端到端代理，并公开了完整的 Open/Blind 分集、资源开销与读者-裁判敏感性审计。

- **七套系统配置与金标参考控制**：全部七套系统在相同 966 题与 809,170 份导出文件上运行（禁止访问构造计划与参考标注）。四套检索管线——`BM25`、`Dense`（`Qwen3-Embedding-4B`）、`Hybrid`（BM25+Dense RRF 融合）与 `Hybrid + Reranker`（加 `Qwen3-Reranker-4B`）——统一将检索结果送入固定 `GPT-6.1-sol` 阅读器（medium 推理）；`Bash Agent + reader` 沿用 EnterpriseRAG-Bench 风格以 `GPT-5.6-terra` 执行壳层检索并交给同一 `GPT-6.1-sol` 阅读器；`GPT-6.1-sol agent` 与 `Claude Sonnet 5 agent` 则端到端自行检索、阅读与作答。单独协议下的 `Gold-evidence reference` 达 97.00% 正确率、98.62% 完整度与 **96.17%** 组合分（表 1），确认题目在给定金标证据时近乎可解，瓶颈主要位于检索与跨文件整合。
- **算力披露与读者-裁判敏感性**：表 A20 明确披露巨大计算成本差异——四套检索管线每题仅耗 2.7–2.9 万输入词元与 11.2–13.6 秒中位耗时，而 `GPT-6.1-sol agent` 耗 9.3 万词元/331.5 秒、`Claude Sonnet 5 agent` 耗 29.2 万词元/200.5 秒、`Bash Agent` 更达 **132.2 万输入词元、32.7 次工具调用与 499.7 秒**。表 3 与表 A21 在固定证据上检验跨模型偏差：切换 Claude 裁判使组合分显著高出 +2.76 至 +4.14 分，而切换 Claude 阅读器因出现 91 例无答案拒答导致组合分下降 -5.95 分。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表1：EnterpriseSaga 全语料 966 道企业跨系统问答（580 Open + 386 Blind；802 多跳、143 综合、21 单文件；12 套企业系统共 809,170 导出文件、1.213B 词元），GPT-6.1-sol（medium 推理）作为统一裁判，报告 7 套检索与代理系统的正确率 Corr. (%)、子事实完整度 Comp. (%)、逐题乘积均值主指标 Combined Score (%) 与最终 20 文件证据召回率 Recall@20 (%)。

| 系统 | Corr. (%) | Comp. (%) | Combined Score (%) | Recall@20 (%) |
|---|---|---|---|---|
| Bash Agent + reader | 47.10 | 58.19 | 45.85 | 48.20 |
| GPT-6.1-sol agent | 45.13 | 54.57 | 43.60 | 51.23 |
| Hybrid + Reranker + reader | 38.72 | 52.06 | 37.28 | 51.99 |
| Claude Sonnet 5 agent | 35.40 | 43.36 | 33.58 | 46.74 |
| Hybrid + reader | 26.50 | 39.50 | 25.49 | 41.76 |
| BM25 + reader | 21.53 | 35.25 | 20.46 | 40.49 |
| Dense + reader | 19.36 | 31.63 | 18.43 | 27.74 |

全语料七套系统的主指标 `Combined Score` 全部停留在 **46% 以下**（最高 `Bash Agent + reader` **45.85%**、`GPT-6.1-sol agent` **43.60%**），远低于金标证据参考的 **96.17%**，处于鲜明未饱和前沿。结果呈现三大核心发现：第一，**精排远比初检融合重要**：在固定阅读器下，从 `BM25` 到 `Hybrid` 仅提升 5.03 分（20.46%→25.49%），而加入 `Qwen3-Reranker-4B` 一举拉升 **+11.79 分**至 37.28%（并取得全场最高 `Recall@20` **51.99%**，甚至击败 `Claude Sonnet 5 agent` 的 33.58%）。第二，**多跳与综合题型发生剧烈排名反转（表 2）**：在 802 道多跳题上，迭代探索型的 `GPT-6.1-sol agent`（45.13%）与 `Bash Agent`（44.93%）大幅领先 `Hybrid + Reranker`（35.31%）；但在 143 道需高覆盖汇总的综合题上，`Hybrid + Reranker`（**43.97%**，综合完整度 79.99%）与 `Hybrid`（43.32%）反超 `GPT-6.1-sol agent`（骤降至 **29.55%**，完整度 62.19%）达 14.42 个百分点，而 `Claude Sonnet 5 agent` 更跌至 22.50%。第三，表 A19 表明 Open（580 题）与 Blind（386 题）排名一致（`Bash Agent` 45.02% / 47.09%，`GPT-6.1-sol` 41.82% / 46.29%），同时 52 组扩容实验证实随着背景文件扩张、答案质量持续下滑。

[arXiv:2612.25235v1](https://arxiv.org/html/2612.25235v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

EnterpriseSaga 将连贯多系统企业 RAG 推向十亿词元规模并提供了少见的 Open/Blind 分集与成本/敏感性审计，但全合成构建、同族模型耦合与未配平算力仍是重要解释边界。

- **边界与混杂**：整个 1.213B 词元语料、966 道问答与参考子事实均由 GPT-5.6 系列模型（`GPT-5.6-terra`、`GPT-5.6-luna`、`GPT-5.6-sol`，表 A16）合成，且主评测阅读器与主裁判同属 OpenAI 家族（`GPT-6.1-sol`），表 3 已证实跨家族裁判/阅读器差异高达 -5.95 至 +4.14 分，因此不能排除同族风格与表达偏好；各系统计算预算相差近 50 倍（`Bash Agent` 每题 132.2 万输入词元/500 秒 vs `Hybrid + Reranker` 2.9 万词元/13.6 秒），表 1 属于非等预算系统形态对比；附录 C.3 对 100 题的修订前人工审计曾发现 22 题参考有据性部分不足与 6 题子事实实质缺陷，虽声称在实验前已修正，但未公布修正后的二次人工复测指标。
- **未覆盖缺口与下一步**：语料为纯英文静态只读导出，不含真实企业表格二进制/图表视觉内容、基于角色权限（RBAC）的访问隔离与冲突写入状态，且端到端代理仅测了两款闭源前沿模型（无开源代理模型）；下一步控制应在统一词元/时间预算下补充多家族裁判与开源代理（如 DeepSeek/Qwen/Kimi）评测，并引入权限感知检索与修订后公开质量复审。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.25235v1](https://arxiv.org/html/2612.25235v1) · [Official Leaderboard](https://enterprisesaga-leaderboard.onrender.com/)
