# ALET

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-23` · [原始来源](https://arxiv.org/html/2612.39880v1)<br>
> **Gemma-4-26B-A4B-it (On/BF16) — Decision Accuracy (%): 90.94%** (17 组 TFCL 配置第一（95% CI [87.3, 94.2]，Hard 68.06%，56/80 完美对话）)；**MiMo-V2.6-Pro (On/FP8) — Hard Decision Accuracy (%): 72.22%** (26 段难对话子集第一（Decision 89.26%，Muse-Glimmer-1.5-30B Hard 70.83%）)<br>
> <sub>表 2：ALET（TFCL）100 段多轮土耳其语对话、298 个非停止动作决策位精确匹配准确率 Decision（%）。<em>TFCL 参评配置在推理开关、量化精度与生成上限上并不统一，且 100 段对话规模下顶部 9 组置信区间重叠、Hard 子集零组 Holm 显著。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](alet.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-tool) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/alet.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Tool-Use & Enterprise Workflows · 🔭 前沿 (Frontier) · `2026-12-23` |
| **核心考察** | 原生多轮土耳其语函数调用基准与 TFCL 榜单（100 段对话、11 领域、剔除 192 个简单停止位后 298 个动作决策位），分析 28 组配置 13,720 条预测并以聚类自助法与 Holm 检验审计小样本榜单显著性，Decision 最高 90.94%、Hard 仅 72.22%。 |
| **评测维度** | `函数与 API 调用` · `多轮用户协同交互` · `对话与长期历史` · `离线执行轨迹` · `执行成功` · `轨迹质量` · `确定性指标` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.39880v1) · [📦 数据](https://huggingface.co/datasets/canbingol/turkish-conversational-tool-call) · [📊 结构化结果 JSON](../data/results/alet.json) · [📚 引用 0](https://openalex.org/W7254366670) |
| **相关评测** | [CRM-Agent-Bench](crm-agent-bench.md) · [MultiVerse](multiverse.md) · [ToolSandbox](toolsandbox.md) · [CCVABench](ccvabench.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/alet-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/alet-light.svg" />
  <img alt="ALET 主轨道成绩对比图（Decision Accuracy (%)）" src="../assets/charts/alet-light.svg" width="100%" />
</picture>

<sub>Decision Accuracy (%) · 23 条已记录结果 · 15 个骨干模型 · 已记录最佳：90.94%（Reasoning On · BF16 · cap 8192 / Gemma 4 26B A4B） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/alet.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部正文（Introduction、Benchmark Design & Screening、Evaluation Protocol & Statistical Analysis、TFCL & Expanded Results、Stability & Repeatability 与 Limitations）及全部表格（表 1 动作难度分布、表 2 完整 28 配置结果、表 3 可检测差距统计、表 4 并列与重复对照及表 5 重复运行方差），并核验 HuggingFace 数据集页面在线可访问（注：论文提及的 GitHub 代码仓与 TFCL Space 链接截至 2026-12-28 暂不可达）；未独立复现实验。

[arXiv:2612.39880v1](https://arxiv.org/html/2612.39880v1) · [HuggingFace Dataset](https://huggingface.co/datasets/canbingol/turkish-conversational-tool-call)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

ALET（配套土耳其语函数调用榜单 TFCL）以**低/中资源黏着语（土耳其语）多轮对话场景下，“何时该调工具、何时不该调工具以及如何精确填参”的离线动作决策准确率**为测量对象，并专门用严格统计检验剖析小型多轮函数调用榜单的分辨率边界与分数虚高陷阱。

- **多贡献者原生土耳其语对话与去水分 Decision 评分**：15 位贡献者围绕 11 个真实服务领域原创编写 112 段多轮土耳其语工具调用场景，先导测试剔除 12 段可被 `Qwen3.5-0.8B` 无错解出的过易样本后保留 **100 段活跃对话**（20 易、54 中、26 难；共 288 条用户消息、**490 个助手响应位**与 223 条工具返回消息）。ALET 的关键方法论贡献是指出传统全位点 `Full` 指标被 **192 个机械化的工具返回后停止位（post-result stops）**严重稀释；剔除后得到 **298 个真实动作决策位（Decision）**（215 次用户后调工具、73 次用户后拒调/直答、10 次工具返回后链式连调），并进一步切分 **Main**（80 段中/难对话 240 决策位）与 **Hard**（26 段难对话 72 决策位）。
- **相比既有基准**：相比以英语为主的 [BFCL](bfcl.md)、[ComplexFuncBench](complexfuncbench.md)、[ToolSandbox](toolsandbox.md) 与 [ToolBench](toolbench.md)，ALET 既提供了原生多轮土耳其语工具调用测试集（非英语机翻），又引入了**对话聚类自助法 95% 置信区间（conversation-cluster bootstrap）**与 **Holm 校正配对置换检验**，以及 3 模型 × 3 次重复运行（4,410 条重复预测）来直接量化榜单排名的统计显著性与不可分辨区间。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

ALET 采用**固定参考前缀离线重放 + 精确调用/参数匹配**协议，共分析 **28 组模型配置产生的 13,720 条预测**（17 组 TFCL 核心榜单配置 + 11 组扩展 Qwen3/对照配置）及 4,410 条重复运行记录，同时透明报告推理开关、量化精度与输出 Token 上限差异对公平比较的影响。

- **固定前缀精确匹配与四口径评分**：每一助手位置提供完全相同的上游标准历史与工具返回结果，模型预测的函数名与参数结构须与参考标注精确一致；除主指标 `Decision`（298 位）与 `Main`（240 位）外，还同时报告 `Full`（490 位）、`Hard`（72 位）以及完美对话数 `P`（80 段 Main 对话中零失误通过段数）。
- **统计分辨力审计**：论文并未把排行榜微小分差当作真实能力排序，而是对全员两两配对运行 Holm 校正检验（表 3–4）——结果发现尽管 `Decision` 涵盖 298 个位点，顶部 9 组配置（87.58%–90.94%）的 95% 置信区间大面积重叠；而在仅 72 个决策位的 `Hard` 子集上，全表所有配对中**零组差异达到 Holm 统计显著**，警示社区切勿过度解读百题规模榜单上的细微排名波动。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表 2：ALET（Turkish Function Calling Leaderboard, TFCL）17 组核心配置在 100 段多轮土耳其语对话（11 领域、490 个助手位）上的离线固定前缀精确匹配结果，主指标为排除 192 个简单工具后停止位后的 Decision 准确率（298 个动作决策位，%），并列展示 Main（240 个中/难决策位）、Full（全部 490 位）与 Hard（26 段难对话 72 个决策位）准确率（%）。

| 配置（模式/精度） | Cap | Decision (%) | Main (%) | Full (%) | Hard (%) |
|---|---|---|---|---|---|
| Gemma-4-26B-A4B-it (On/BF16) | 8192 | 90.94 | 88.75 | 92.86 | 68.06 |
| Nemotron-3.5-Super-VL (On/FP4) | 4096 | 89.93 | 87.50 | 91.63 | 68.06 |
| MiMo-V2.6-Pro (On/FP8) | 4096 | 89.26 | 86.67 | 91.43 | 72.22 |
| Muse-Glimmer-1.5-30B (On/BF16) | 8192 | 87.92 | 85.42 | 91.02 | 70.83 |
| Qwen3.5-27B (Off/BF16) | 1024 | 87.92 | 85.00 | 91.84 | 66.67 |
| GPT-5.6 Terra (Low) | 8000 | 87.92 | 85.00 | 91.43 | 63.89 |
| Gemma-4-31B-it-turbo (Off/FP4) | 4096 | 87.58 | 84.58 | 92.04 | 65.28 |
| Gemma-4-31B-it (Off/BF16) | 1024 | 87.58 | 84.58 | 92.04 | 62.50 |
| Qwen3.8-27B (Off/BF16) | 1024 | 87.58 | 84.58 | 91.02 | 66.67 |
| MAGİBU Melez (On/W4A16) | 8192 | 85.91 | 82.50 | 89.59 | 59.72 |
| Inkling-2-Mini (On/NVFP4) | 8192 | 85.57 | 82.50 | 88.78 | 68.06 |
| Gemma-4-26B-A4B-it (Off/BF16) | 1024 | 84.56 | 80.83 | 90.20 | 55.56 |
| Qwen3.5-9B (Off/BF16) | 1024 | 83.89 | 80.00 | 88.78 | 62.50 |
| DeepSeek-V4.1-Flash-1214 (On/FP8) | 4096 | 82.89 | 80.83 | 84.69 | 68.06 |
| Qwen3.5-2B (Off/BF16) | 1024 | 66.78 | 62.08 | 76.94 | 50.00 |
| Gemma-4-E4B-it (Off/BF16) | 1024 | 66.44 | 61.25 | 78.57 | 50.00 |
| Qwen3.5-0.8B† (Off/BF16) | 1024 | 51.34 | 47.50 | 67.35 | 31.94 |

表 2 呈现三项清晰信号：第一，**去水分后的 `Decision` 指标（最高 90.94%）接近饱和边缘，但 `Hard` 子集仍具较大空间（最高仅 72.22%）**——`Gemma-4-26B-A4B-it (On/BF16)` 以 **90.94%** `[87.3, 94.2]` 居 `Decision` 榜首（Main 88.75%，完美对话 56/80），`Nemotron-3.5-Super-VL`（89.93%）与 `MiMo-V2.6-Pro`（89.26%）紧随其后；但在 26 段难对话（Hard）上，`MiMo-V2.6-Pro`（**72.22%**）与 `Muse-Glimmer-1.5-30B`（**70.83%**）反超榜首，且多数配置徘徊在 55%–68%；第二，**开启思考模式对土耳其语多轮决策增益显著**——同一 `Gemma-4-26B-A4B-it` 开启推理（8,192 上限）比关闭推理（1,024 上限）在 `Decision` 上高出 **6.38 个百分点**（90.94% vs 84.56%）、在 `Hard` 上高出 **12.50 个百分点**（68.06% vs 55.56%），扩展面板中 `Qwen3-4B-Thinking-2507` 亦比 `Instruct` 暴涨 **13.42 个百分点**（83.89% vs 70.47%）；第三，**小参数模型（≤4B 非思考）仍大幅落后**（`Qwen3.5-2B` 66.78%、`Gemma-4-E4B` 66.44%、受先导筛选偏差影响的 `Qwen3.5-0.8B†` 51.34%）。

[arXiv:2612.39880v1](https://arxiv.org/html/2612.39880v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

ALET 为土耳其语多轮工具调用建立了开源数据集与难得的统计显著性审计，但离线精确匹配、百段小样本规模与跨配置硬件/推理设定异构性界定了其有效边界。

- **边界与混杂**：评测采用**单一参考精确匹配**且未对模型预测进行人工语义复裁，可能误判合法的等价工具调用、参数改写或合理澄清；离线固定前缀重放无法捕捉真实交互中早期错误引发的级联漂移；活跃集仅 100 段对话（Hard 仅 72 个决策位），统计功效有限导致顶部 9 组模型置信区间高度重叠、Hard 子集零组 Holm 显著配对；TFCL 17 组配置的推理开关（On/Off/Low）、量化精度（BF16/FP8/FP4/W4A16/NVFP4）与生成上限（1,024–8,192 Token）并不统一，产生显著协议混杂；用 `Qwen3.5-0.8B` 剔除 12 段过易对话也对该模型分数造成轻微负面筛选偏差；截至 2026-12-28 仅 HuggingFace 数据集可公开访问，论文列出的 GitHub 代码与 TFCL Space 暂不可达。
- **未覆盖缺口与下一步**：基准仅覆盖土耳其语单语种离线轨迹，未包含可执行实时后端沙盒、并行多工具依赖、工具报错恢复及端到端安全合规约束；下一步控制应恢复公开评测脚本仓库，在统一推理预算与 BF16 精度下重测全部参评模型，并扩充 Hard 类多步链式调用至 300+ 对话以获得足以区分前沿模型的统计功效。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.39880v1](https://arxiv.org/html/2612.39880v1) · [HuggingFace](https://huggingface.co/datasets/canbingol/turkish-conversational-tool-call)
