# CloudDBOpsBench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-22` · [原始来源](https://arxiv.org/html/2612.36383v1)<br>
> **ReAct · GPT-6.1-sol — Full-task Completion Rate (FCR, %): 42.15%** (5 套配置最高（TUR 96.30%，TCR 75.54%，SVR 0.21%）)；**ReAct · DeepSeek-V4.1-Flash — Full-task Completion Rate (FCR, %): 34.05%** (开源骨干最高（DBAIOps 达 60.17% TCR 但 SVR 达 7.49%）)<br>
> <sub>表3：CloudDBOpsBench 全集 975 项云数据库运维任务（6 产品 × 23 类异常 + 6 类辅助），端到端完整完成率 FCR（%）。<em>实验绑定 Tencent Cloud 实时实例且仅测 3 款骨干模型；DBAIOps 与 D-Bot 自带领域知识库而非完全零先验对比。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](clouddbopsbench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-data) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/clouddbopsbench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Data Agents · 🔭 前沿 (Frontier) · `2026-12-22` |
| **核心考察** | 交互式云数据库运维智能体基准，覆盖 6 大云数据库产品（MySQL、Redis、TDSQL-C、PostgreSQL、SQL Server、MongoDB）上的 975 项任务、23 类异常诊断与 6 类运维辅助场景，引入多路径步骤级过程评测（TUR/TCR/FCR/SVR），揭示理解率高达 96.3% 但完整完成率最高仅 42.15%。 |
| **评测维度** | `端到端分析` · `数据工程与 Warehouse` · `数据库与表格` · `多源与异构数据` · `执行成功` · `轨迹质量` · `鲁棒性与安全` · `效率与成本` · `可执行验证` · `LLM Judge` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.36383v1) · [💻 代码](https://github.com/DBXAI/CloudDBOpsBench) · [📊 结构化结果 JSON](../data/results/clouddbopsbench.json) · [📚 引用 0](https://openalex.org/W7254016045) |
| **相关评测** | [DataTrace](datatrace.md) · [OntologyBench (Enterprise Data)](ontologybench-enterprise.md) · [WarehouseReliabilityBench](warehouse-reliability-bench.md) · [Data Agent Benchmark (DAB)](data-agent-benchmark.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/clouddbopsbench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/clouddbopsbench-light.svg" />
  <img alt="CloudDBOpsBench 主轨道成绩对比图（Full-task Completion Rate (FCR, %)）" src="../assets/charts/clouddbopsbench-light.svg" width="100%" />
</picture>

<sub>Full-task Completion Rate (FCR, %) · 10 条已记录结果 · 3 个骨干模型 · 已记录最佳：42.15%（ReAct / GPT-6.1 Sol） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/clouddbopsbench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 原始材料阅读与来源核验

- **阅读状态**：已阅读原文全部正文（Introduction、Preliminaries and Overview、Benchmark Construction、Trace-Based Step-Level Evaluation、Experiments、Related Work、Conclusion；含对比表 1、步骤参考示例表 2 与主实验表 3 及产品/层级/过程可靠性细粒度分析），并核验 GitHub 仓库在线可访问；未独立复现实验。
- **核验来源**：
- [arXiv:2612.36383v1](https://arxiv.org/html/2612.36383v1) — `https://arxiv.org/html/2612.36383v1`
- [Official GitHub](https://github.com/DBXAI/CloudDBOpsBench) — `https://github.com/DBXAI/CloudDBOpsBench`
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与方法创新

CloudDBOpsBench 的核心**测量对象**是自主智能体在真实托管云数据库环境中的端到端运维与排障过程，而不仅是离线静态诊断文本或单机 SQL 调优。**相比**此前 DBPA（离线、2 种引擎、2 级异常、无辅助域）、DBA-Bench（本地、2 种引擎、3 级异常、无步骤级指标）与 DiagDBench（本地、2 种引擎、无运维辅助与步骤评测），CloudDBOpsBench 首次将评测推进至真实托管云控制面与数据库引擎耦合场景，覆盖 MySQL、Redis、TDSQL-C、PostgreSQL、SQL Server 与 MongoDB 六大数据库产品，同时构建 4 级运维层级（硬件与 OS、数据库内核、实例运维、云平台服务）、23 类异常诊断（676 题）与 6 类运维辅助（299 题，共 975 题）。

方法上，基准通过专家知识与多智能体探索轨迹反例迭代构造**多路径步骤级参考（multi-path step-level reference）**，把每个任务的合法排障路径表示为关键步骤图，对每个关键步骤分离“意图理解（Intent Understanding）”与“步骤完成（Step Completion）”两类证据标准。评测时将标准化轨迹事件归因到各关键步骤，结合程序化状态校验与基于证据的 LLM 判定，输出四项核心过程与结果指标：任务理解率（TUR）、步骤完成率（TCR）、全部关键步骤同时满足的端到端完整完成率（FCR）以及安全约束违约率（SVR），同时记录执行时长、词元数、工具调用次数（TCC）与失败工具调用次数（TFC）。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 评测协议与公平比较控制

在**评测协议**设计上，全部 975 项任务部署于 Tencent Cloud 真实云数据库实例，按任务配置文件动态拉起对应引擎版本、实例规格、拓扑参数与合成压测负载。所有受测系统共享一套统一的通用云运维工具集，涵盖数据库访问与 SQL/命令执行、可观测性指标与日志查询、实例参数与重启管理以及云平台服务 API；受测系统完全隔离于评测参考步骤与基准定制规则。

为保证**公平比较**与架构拆解，作者在同一工具接口下评测三类代表架构与三款骨干模型（GPT-6.1-sol、DeepSeek-V4.1-Flash、GLM-5.3）：零领域先验知识库的通用 ReAct（分别配 GPT-6.1-sol、DeepSeek-V4.1-Flash、GLM-5.3），以及保留各自官方知识库与专有检索机制的 DBAIOps（DeepSeek-V4.1-Flash）与 D-Bot（DeepSeek-V4.1-Flash），从而可在固定 DeepSeek-V4.1-Flash 骨干上分离领域知识图谱/多智能体协同相对纯 ReAct 的净收益与安全代价。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 定量证据与核心结果

- **证据来源**：https://arxiv.org/html/2612.36383v1（Table 3）
- **实验条件**：表3：CloudDBOpsBench 全集 975 项云数据库运维任务（676 项跨 23 类异常诊断 + 299 项跨 6 类运维辅助，覆盖 MySQL、Redis、TDSQL-C、PostgreSQL、SQL Server 与 MongoDB，运行于 Tencent Cloud 实时实例），采用多路径步骤级轨迹评测，报告任务理解率 TUR、步骤完成率 TCR、完整完成率 FCR、安全违约率 SVR 及耗时与词元消耗。

| 系统 / 模型 | TUR (%) | TCR (%) | FCR (%) | SVR (%) | Time (s) | Tokens (K) |
|---|---:|---:|---:|---:|---:|---:|
| ReAct (GPT-6.1-sol) | 96.30 | 75.54 | 42.15 | 0.21 | 209.12 | 71.27 |
| ReAct (DeepSeek-V4.1-Flash) | 88.70 | 56.68 | 34.05 | 3.90 | 490.73 | 550.12 |
| DBAIOps (DeepSeek-V4.1-Flash) | 94.84 | 60.17 | 31.90 | 7.49 | 397.90 | 471.25 |
| ReAct (GLM-5.3) | 81.74 | 46.19 | 27.59 | 2.05 | 557.97 | 257.53 |
| D-Bot (DeepSeek-V4.1-Flash) | 92.57 | 41.45 | 12.31 | 0.72 | 354.45 | 146.79 |

- **理解与落地的巨大断层**：全部五套系统任务理解率（TUR）均在 `81.74%–96.30%`，但严格端到端完整完成率（FCR）最高仅 `42.15%`（ReAct + GPT-6.1-sol），其余四套均低于 `35%`，表明云数据库运维的主要瓶颈已不在意图识别，而在跨步骤证据采集、根因闭环与安全执行。
- **专用 AIOps 框架的双刃剑效应**：在固定 `DeepSeek-V4.1-Flash` 下，DBAIOps 将步骤完成率 TCR 由 ReAct 的 `56.68%` 提至 `60.17%`，但端到端 FCR 反降至 `31.90%`（ReAct 为 `34.05%`）且安全违约率 SVR 飙升至 `7.49%`（ReAct + GPT-6.1-sol 仅 `0.21%`）；D-Bot 因树搜索与工具调用不适配云场景，FCR 仅 `12.31%`。
- **效率与可靠性差距**：ReAct (GPT-6.1-sol) 兼具最高精度与最低开销（均值 `209.12s`、`71.27K` tokens、工具调用 `17.38` 次、失败调用 `3.55` 次），而 ReAct (DeepSeek-V4.1-Flash) 消耗 `550.12K` tokens 与 `45.36` 次工具调用（失败 `11.78` 次）。
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 结论边界、混杂因素与未覆盖缺口

当前结果的**结论边界**与主要**混杂**因素体现在四点：**第一**，全部实时任务依赖 Tencent Cloud 控制面 API 与产品配置，其分数上限（`42.15%` FCR）受单一云厂商文档习惯与 API 语义影响，跨云迁移泛化尚未验证；**第二**，骨干模型仅覆盖 3 款（缺少 Claude 5.x、Gemini 4 与 GPT-6.2/6.3 系列前沿模型），且 DBAIOps 与 D-Bot 携带了官方知识库与专用工具，与零知识库 ReAct 存在先验**限制**差异；**第三**，步骤归因与证据充分性评测结合了程序化校验与 LLM 裁判，原文未报告 LLM 步骤判定在 6 类数据库引擎上的分引擎人工一致率；**第四**，单次运行评测尚未量化实时云环境负载抖动引发的跨次方差。

**未覆盖**的评估**缺口**与**下一步**对照建议：将任务适配至多云托管控制面（AWS RDS、GCP Cloud SQL、Azure SQL/Cosmos DB）以剔除单一厂商偏置，补齐多家族前沿推理模型并在无知识库与等预算工具配额下做严格受控对比，同时公开步骤级 LLM 裁判相对资深 DBA 盲审的逐引擎一致性校准报告。
<!-- EVIDENCE:limitations:END -->
