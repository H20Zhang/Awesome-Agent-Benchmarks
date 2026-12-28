# CDBFlow

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-11` · [原始来源](https://arxiv.org/html/2612.17886v1)<br>
> **GPT-6.1-Sol — Overall Answer Score (0–100): 55.21** (9 套系统最高（Hard 47.25，Unanswerable 89.67）)；**CIR-SQL · Qwen3.8-27B — Overall Answer Score (0–100): 48.77** (专用 Text-to-SQL 框架最高（较裸 Qwen3.8-27B 30.73 提升 +18.04）)<br>
> <sub>表3：CDBFlow 1,000 道中文保留表数据库问答工作流测试集（5 次运行均值，GPT-6.2-Sol 裁判），Overall 总分（0–100）。<em>终态得分由 GPT-6.2-Sol 裁判评定（相对人工存在 +0.023 至 +0.035 正偏置），且 5 套 SQL 方法仅在 Qwen3.8-27B 上评估。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](cdbflow.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-data) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/cdbflow.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Data Agents · 🔭 前沿 (Frontier) · `2026-12-11` |
| **核心考察** | 中文端到端数据库问答工作流基准，覆盖 14 个 SQLite 库、152 张表与 789 万行真实业务数据，含 40,000 训练题与 1,000 道保留表测试题（单表、库内多表、跨库与不可答），附完整分步 SQL 与中间结果标注（GPT-6.1-Sol 最高 55.21/100）。 |
| **评测维度** | `Text-to-SQL` · `端到端分析` · `业务语义与交付` · `数据库与表格` · `多源与异构数据` · `回答质量` · `执行成功` · `鲁棒性与安全` · `可执行验证` · `LLM Judge` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.17886v1) · [💻 代码](https://github.com/WisdomShell/CDBFlow) · [📦 数据](https://huggingface.co/collections/WisdomShell/cdbflow) · [📊 结构化结果 JSON](../data/results/cdbflow.json) · [📚 引用 0](https://openalex.org/W7251523868) |
| **相关评测** | [WarehouseReliabilityBench](warehouse-reliability-bench.md) · [OntologyBench (Enterprise Data)](ontologybench-enterprise.md) · [Spider 2.0](spider-2.md) · [Data Agent Benchmark (DAB)](data-agent-benchmark.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/cdbflow-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/cdbflow-light.svg" />
  <img alt="CDBFlow 主轨道成绩对比图（Overall Answer Score (0–100)）" src="../assets/charts/cdbflow-light.svg" width="100%" />
</picture>

<sub>Overall Answer Score (0–100) · 9 条已记录结果 · 4 个骨干模型 · 已记录最佳：55.21（直连 · GPT-6.1 Sol） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/cdbflow.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 原始材料阅读与来源核验

- **阅读状态**：已阅读原文全部正文及附录（含数据集构成表 1、中文基准对比表 2、9 套系统 5 次运行主表 3、不可答证据缺口表 4、人工一致性表 5、跨库下界表 6 与单表依赖失败表 7），并核验 GitHub 与 HuggingFace 集合在线可访问；未独立复现实验。
- **核验来源**：
- [arXiv:2612.17886v1](https://arxiv.org/html/2612.17886v1) — `https://arxiv.org/html/2612.17886v1`
- [Official GitHub](https://github.com/WisdomShell/CDBFlow) — `https://github.com/WisdomShell/CDBFlow`
- [HuggingFace Collection](https://huggingface.co/collections/WisdomShell/cdbflow) — `https://huggingface.co/collections/WisdomShell/cdbflow`
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与方法创新

CDBFlow 的核心**测量对象**是中文数据库智能体从**开放目录源发现（Source Discovery）、多步可执行 SQL 推理到最终中文答案生成与不可答拒答**的端到端分析工作流能力。**相比**既有中文 Text-to-SQL 基准（TableQA、CSpider、DuSQL、CHASE、SeSQL、Falcon）普遍预先给定目标库表、偏重单条 SQL 翻译且缺乏多步中间执行结果标注，CDBFlow 基于 AKShare 金融数据、Alibaba 集群追踪与 Tianchi 真实业务表构建了 14 个 SQLite 数据库（152 张表、789 万行数据），切分为 40,000 道训练题（11 库 110 表）与 1,000 道严格保留表测试题（8 库 42 张未见表）。

测试集涵盖单表（659 题）、库内多表（171 题）与跨库联合（170 题），其中 `80.0%` 需要至少两步依赖 SQL，并专门包含 52 道不可答请求（区分“缺少数据”与“缺少关联键”两类证据缺口）。每道题均提供完整参考数据库、参考表、分步可执行 SQL、每步中间查询结果与最终中文标准答案，既支持端到端最终回答评分，也支持分步执行与依赖深度细粒度诊断。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 评测协议与公平比较控制

在**评测协议**方面，所有系统在测试阶段面对相同 1,000 道保留表中文问题与完整 152 张表目录说明，自主选表、生成并执行 SQL（单条 SQL 报错最多允许 1 次重试），依据执行返回结果产出最终中文回答。最终回答由 `GPT-6.2-Sol` 相对参考答案按 0–100 打分（允许等价表述与不同合法查询路径），每套系统独立运行 5 次取均值。作者在表 5 抽样检验了裁判与两位人类标注员的一致性：`GPT-6.2-Sol` 与人工 MAE 为 `0.0553–0.0603`（偏差 `+0.023` 至 `+0.035`），接近两位人类标注员之间 `0.0397` 的 MAE。

为实现跨范式的**公平比较**，实验同步评测 4 款通用大模型（GPT-6.1-Sol、DeepSeek-v4.1-flash、GPT-6-luna、Qwen3.8-27B）与 5 套代表性 Text-to-SQL 方法（全部统一固定在 `Qwen3.8-27B` 上：SDE-SQL、GBV-SQL、BASE-SQL 在 40K 训练集上 LoRA 微调 1 轮，FGCSQL 与 CIR-SQL 直接推理），清晰呈现检索/工作流工程相对裸模型的净增益。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 定量证据与核心结果

- **证据来源**：https://arxiv.org/html/2612.17886v1（Table 3）
- **实验条件**：表3：CDBFlow 测试集 1,000 道中文数据库问答工作流题目（跨 8 库 42 张保留表，含 659 单表、171 库内多表、170 跨库，948 可答与 52 不可答，80% 需至少两步 SQL；每条 SQL 允许 1 次重试，每系统 5 次运行均值，GPT-6.2-Sol 按 0–100 打分），报告 Easy/Medium/Hard、Single/Within-DB/Cross-DB、Unanswerable 与 Overall 总分。

| 系统 / 模型 | Easy | Medium | Hard | Single | Within-DB | Cross-DB | Unans. | Overall |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| GPT-6.1-Sol | 66.58 | 67.72 | 47.25 | 46.04 | 57.77 | 88.20 | 89.67 | 55.21 |
| CIR-SQL (Qwen3.8-27B) | 68.74 | 62.29 | 37.60 | 42.49 | 41.23 | 80.71 | 88.06 | 48.77 |
| BASE-SQL (Qwen3.8-27B) | 64.09 | 58.66 | 37.08 | 39.87 | 44.36 | 76.09 | 58.73 | 46.80 |
| FGCSQL (Qwen3.8-27B) | 63.06 | 57.27 | 35.72 | 38.59 | 43.56 | 74.21 | 63.94 | 45.50 |
| SDE-SQL (Qwen3.8-27B) | 65.87 | 52.99 | 34.76 | 38.16 | 33.73 | 80.66 | 49.90 | 44.63 |
| GBV-SQL (Qwen3.8-27B) | 62.61 | 54.53 | 34.57 | 39.11 | 32.98 | 75.07 | 63.17 | 44.17 |
| DeepSeek-v4.1-flash | 57.73 | 51.93 | 33.46 | 35.93 | 39.68 | 67.95 | 58.77 | 42.01 |
| GPT-6-luna | 52.92 | 56.75 | 29.41 | 35.64 | 43.77 | 50.65 | 77.69 | 39.58 |
| Qwen3.8-27B | 35.23 | 32.80 | 28.54 | 25.65 | 36.06 | 45.05 | 32.65 | 30.73 |

- **整体仍具显著提升空间，Hard 题全员不足 50 分**：`GPT-6.1-Sol` 以 `55.21` 居首，但在占比 `60%` 的 Hard 子集上仅得 `47.25`；所有五套基于 `Qwen3.8-27B` 的专用方法较裸模型（`30.73`）大涨 `+13.4` 至 `+18.0` 分（`CIR-SQL` 达 `48.77`、`BASE-SQL` `46.80`），甚至显著反超直接提示的 `DeepSeek-v4.1-flash`（`42.01`）与 `GPT-6-luna`（`39.58`）。
- **深层步骤依赖与“缺失关联键”不可答是核心薄弱点（表 4 与表 7）**：单表多步依赖深度达到两层及以上时，共享执行失败率由无依赖的 `1.0%` 升至 `6.9%`，其中含“峰值日期”措辞的时段筛选题失败率高达 `30.3%`；而在跨库不可答题上，面对“缺少数据”时仅 `4.0%` 跑出非空结果，但面对“缺少关联键”时高达 `78.0%` 仍能跑通误导性 SQL 并将非空假结果（`68.0%`）喂给答案生成器。
- **跨库得分反高于单表的结构性发现（表 6）**：控制难度分布后，全部 9 套系统的跨库均值仍高于单表（下界差值 `+3.04` 至 `+37.21`），反映出单表深层多步窗口/嵌套分析比浅层跨库拼接更易触发逻辑失误。
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 结论边界、混杂因素与未覆盖缺口

本基准的**结论边界**与主要**混杂**因素需清晰识别：**第一**，终态答案打分依赖单一 `GPT-6.2-Sol` 裁判，表 5 已显示其相对人工存在 `+0.023–0.035` 的轻微正偏置，且与榜首 `GPT-6.1-Sol` 同属 OpenAI 家族，存在同源裁判偏好风险；**第二**，5 套 Text-to-SQL 框架仅在开源 27B 骨干 `Qwen3.8-27B` 上评测，且未纳入 Claude 5.x、Gemini 4、Qwen4-Max 或 GPT-6.2/6.3 等更强推理骨干；**第三**，全部数据库均为 SQLite 且单次查询仅限 1 次重试，未涵盖企业云数仓方言（BigQuery/Snowflake/PostgreSQL）及多轮自主探索代理循环；**第四**，问题主要经模板构造，致使跨库与单表子集在内在难度分布上存在结构性差异（表 6）。

**未覆盖**的评估**缺口**与**下一步**对照建议：在统一多轮自主 SQL 代理协议下补充跨家族旗舰模型评测，引入非 OpenAI 交叉裁判或基于分步中间结果表的确定性混合校验，并扩展至多方言真实用户自由提问（非模板化）场景。
<!-- EVIDENCE:limitations:END -->
