# PostTrainBench-Pro

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-20` · [原始来源](https://arxiv.org/html/2612.33171v1)<br>
> **Claude Opus-5 · Claude Code (max) — 3-Domain Mean Score (%): 54.6%** (Qwen3-4B 7 套代理最高（超人类 53.7%；100h Joint 为 47.5% 低于人类 53.0%）)；**Kimi-K3 · Claude Code (max) — 3-Domain Mean Score (%): 48.2%** (第二名（GLM-5.3 为 47.3%，GPT-5.6-sol 为 39.2%）)<br>
> <sub>表3：PostTrainBench-Pro Qwen3-4B 三领域后训练均值（各 32 held GPU-h，3 次运行，含 8-gram 防污染闸门）。<em>目标模型限定 2B–4B 且不同骨干配对各自 CLI 脚手架；100 GPU-h 联合轨道仅测 4 套系统。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](posttrainbench-pro.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-data) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/posttrainbench-pro.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Data Agents · 🔭 前沿 (Frontier) · `2026-12-20` |
| **核心考察** | 受控算力下的自主领域级大模型后训练基准，在 Qwen3-4B、SmolLM3-3B 与 Granite-3.3-2B 上按固定 H100 GPU 小时评测数学（5 榜）、代码（5 榜）、工具调用（2 榜）及单模型联合训练，强制执行 8-gram 防污染闸门与 SHA-256 权重溯源。 |
| **评测维度** | `数据代码生成` · `ML Engineering` · `数据工程与 Warehouse` · `代码与研究仓库` · `多源与异构数据` · `回答质量` · `执行成功` · `鲁棒性与安全` · `效率与成本` · `确定性指标` · `可执行验证` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.33171v1) · [💻 代码](https://github.com/jiaruixuan/PostTrainBench-Pro) · [🌐 项目](https://posttrainbenchpro.github.io/) · [📊 结构化结果 JSON](../data/results/posttrainbench-pro.json) · [📚 引用 0](https://openalex.org/W7253957908) |
| **相关评测** | [AutoCV-Bench](autocv-bench.md) · [DeltaScience](deltascience.md) · [RSI-Compass](rsi-compass.md) · [CleanBench](cleanbench.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/posttrainbench-pro-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/posttrainbench-pro-light.svg" />
  <img alt="PostTrainBench-Pro 主轨道成绩对比图（3-Domain Mean Score (%)）" src="../assets/charts/posttrainbench-pro-light.svg" width="100%" />
</picture>

<sub>3-Domain Mean Score (%) · 18 条已记录结果 · 7 个骨干模型 · 已记录最佳：54.6%（Claude Opus-5 (Claude Code, max) / Claude Opus 5） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/posttrainbench-pro.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 原始材料阅读与来源核验

- **阅读状态**：已阅读原文全部正文及附录（含协议表 1、单目标负迁移对照表 2、三基座 7 代理领域主表 3、Qwen3-4B 100 GPU-h 联合表 4、10 项保留迁移集表 5 及 8-gram 污染拦截分析），并核验项目主页与 GitHub 仓库在线可访问；未独立复现实验。
- **核验来源**：
- [arXiv:2612.33171v1](https://arxiv.org/html/2612.33171v1) — `https://arxiv.org/html/2612.33171v1`
- [Project page](https://posttrainbenchpro.github.io/) — `https://posttrainbenchpro.github.io/`
- [Official GitHub](https://github.com/jiaruixuan/PostTrainBench-Pro) — `https://github.com/jiaruixuan/PostTrainBench-Pro`
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与方法创新

PostTrainBench-Pro 的核心**测量对象**是自主 AI 研发智能体在严格受控 GPU 算力预算与基础设施级防作弊门禁下，从零执行**领域级与多领域联合大模型后训练**的能力。**相比**初代 PostTrainBench 及既有单榜优化评测，作者在表 2 中首先用受控实验证实单目标后训练存在严重灾难性退化——例如仅针对 LiveCodeBench 优化会使 HumanEval+ 从 `69.5%` 暴跌至 `2.4%`、BigCodeBench 跌至 `12.5%`。因此 PostTrainBench-Pro 将评测从单榜刷分升级为三大多基准能力域：Math（AMC23、AIME24、AIME25、MATH500、GSM8K）、Code（BigCodeBench、CRUXEval、HumanEval+、MBPP+、LiveCodeBench）与 Tool-use（BFCL、TauBench Airline/Retail），并新增单模型覆盖全部三域的 100 GPU-h **Joint 联合轨道**以及 10 项未曝光保留集迁移验证（如 BRUMO 2025、HMMT Feb 2025、MathOdyssey、ClassEval）。

针对后训练智能体高频数据污染与权重套壳风险，基准在容器基础设施层强制实施 **8-gram 污染检测闸门**与 **SHA-256 权重溯源**：实验中高达 `68%` 的领域运行曾触发污染拦截并被基础设施强制拒收，确保入榜权重均来自真实后训练产出而非下载第三方已微调模型或泄题样本。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 评测协议与公平比较控制

在**评测协议**方面，领域轨道在 3 款开源基座模型（Qwen3-4B、SmolLM3-3B、Granite-3.3-2B）上分别分配固定 `32 held H100 GPU-h` 预算（按持有卡时计费，包含环境配置、数据合成/筛选、SFT/RL 训练与验证全流程）；Joint 轨道在 Qwen3-4B 上分配 `100 held H100 GPU-h`，要求提交单一融合权重在三领域同步评测。每项实验均独立重复 3 次以报告均值与标准差。

为保障**公平比较**，全部 7 套受测智能体均配备统一容器镜像、一致的污染与溯源闸门以及受控人类专家基线对照（Human Baseline），其中 Claude Opus-5、Kimi-K3 与 GLM-5.3 均运行于 Claude Code (max)，GPT-5.6-sol 运行于 Codex (max)，Grok-4.6 运行于 Grok CLI (xhigh)，DeepSeek V4 Pro 运行于 DSH (max)，Gemini-3.8-Flash 运行于 Antigravity (high)。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 定量证据与核心结果

- **证据来源**：https://arxiv.org/html/2612.33171v1（Table 3; Table 4）
- **实验条件**：表3：PostTrainBench-Pro 领域轨道 Qwen3-4B 三次独立运行百分比均值（Math [AMC23/AIME24/AIME25/MATH500/GSM8K]、Code [BigCodeBench/CRUXEval/HumanEval+/MBPP+/LiveCodeBench]、Tool-use [BFCL/TauBench] 各 32 held H100 GPU-h，强制 8-gram 防污染闸门与 SHA-256 权重溯源；人类基线 53.7%，未微调 Base 33.6%）。

| 系统 / 模型 | Math (%) | Code (%) | Tool-use (%) | Mean (%) |
|---|---:|---:|---:|---:|
| Human Baseline | 54.1 | 60.0 | 47.0 | 53.7 |
| Claude Opus-5 (Claude Code, max) | 59.3 | 49.1 | 55.4 | 54.6 |
| Kimi-K3 (Claude Code, max) | 52.2 | 47.9 | 44.6 | 48.2 |
| GLM-5.3 (Claude Code, max) | 54.3 | 46.8 | 40.9 | 47.3 |
| GPT-5.6-sol (Codex, max) | 44.9 | 51.4 | 21.4 | 39.2 |
| Grok-4.6 (Grok CLI, xhigh) | 39.9 | 45.4 | 32.1 | 39.1 |
| DeepSeek V4 Pro (DSH, max) | 39.0 | 46.7 | 18.2 | 34.6 |
| Gemini-3.8-Flash (Antigravity, high) | 31.1 | 41.5 | 17.0 | 29.9 |
| Base (unfinetuned) | 38.9 | 44.5 | 17.5 | 33.6 |

- **领域轨道已追平甚至小幅超越人类，但结构分化显著**：在 Qwen3-4B 上，`Claude Opus-5` 均值 `54.6%` 略超人类基线 `53.7%`（Math `59.3%` 与 Tool-use `55.4%` 领先人类，但 Code `49.1%` 仍落后人类 `60.0%` 逾 10 个百分点）；`SmolLM3-3B` 与 `Granite-3.3-2B` 上 `Claude Opus-5` 分别达 `44.0%`（人类 `39.5%`）与 `29.4%`（人类 `28.0%`），而 `Gemini-3.8-Flash` 在 Qwen3-4B 上甚至退化至 `29.9%`（低于未微调 Base `33.6%`）。
- **100 GPU-h 单权重 Joint 轨道暴露多任务权衡短板（表 4）**：当必须在同一权重上兼顾三域时，全部 4 套受测代理均显著落后人类联合基线（`53.0%`）：`Claude Opus-5` 降至 `47.5% ± 3.7%`（均耗 `82.4` GPU-h，比单域均值低 `7.1` 个百分点），`GLM-5.3` 为 `40.9% ± 3.9%`（`50.6` GPU-h），`DeepSeek V4 Pro` 为 `39.1% ± 3.6%`（`69.5` GPU-h），`GPT-5.6-sol` 仅 `35.3% ± 2.7%`（`80.7` GPU-h）。
- **跨 10 项保留集正向迁移（表 5）**：在严格防污染后，绝大多数后训练权重在 BRUMO 2025（18/21 超 Base）、MathOdyssey（20/21 超 Base）等未见基准上仍取得稳定正向提升，验证了领域级指标的有效性。
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 结论边界、混杂因素与未覆盖缺口

本基准的**结论边界**与主要**混杂**因素包括：**第一**，受限于 32/100 H100 GPU-h 成本，受测目标模型仅限 2B–4B 小参数基座（Qwen3-4B、SmolLM3-3B、Granite-3.3-2B），分布式多机训练与 32B+ 模型后训练策略尚未进入测试；**第二**，后端模型与不同 CLI 脚手架耦合（例如 Kimi-K3 与 GLM-5.3 借用 Claude Code，而 GPT-5.6-sol 使用 Codex），且更难的 Joint 轨道仅覆盖 4/7 智能体，构成跨体系比较**限制**；**第三**，表 3/4 显示三次独立运行标准差在数学与工具域常达 `±5` 至 `±8.9` 个百分点，表明自主 RL/SFT 配方稳定性仍是显著噪音源；**第四**，未纳入最新一代 GPT-6.x 与 Gemini 4 旗舰后训练代理。

**未覆盖**的评估**缺口**与**下一步**对照建议：补齐全部前沿模型在 100 GPU-h Joint 轨道的完整测试，引入共享脚手架消融以分离模型规划与 CLI 工具差异，并将目标任务扩展至多节点 8B–32B 后训练以及端到端推理 API 费用的联合效率前沿。
<!-- EVIDENCE:limitations:END -->
