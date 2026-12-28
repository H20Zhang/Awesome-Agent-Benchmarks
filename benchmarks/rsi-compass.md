# RSI-Compass

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-11` · [原始来源](https://arxiv.org/html/2612.18769v1)<br>
> **Claude Code · Gemini 4 Neon — Total Tasks #1 (of 10): 6/10** (AI Systems 4/6、AI4S 2/4（领跑 5/6 Target Model 与 DualBrain-Retrieval）)；**Claude Code · DeepSeek V4.1 Flash — Total Tasks #1 (of 10): 2/10** (领跑全部 2 项 AI4S BioHarness（Opus 5.5* 2/10，GPT-6.2 Sol 1/10 且 7/10 亚军）)<br>
> <sub>表4：RSI-Compass v0.1 Tier 0 全部 10 项长程研发任务（5 组 Base–Near 族），原生逐题第一名计数（不拼接跨族均分）。<em>v0.1 仅完成 Tier 0/1 实测（Tier 2 递归自改进协议锁定待测），Tier 1 仅基于中档 GLM 5.3 Flash 且 Opus 5.5* 存在模型回退。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](rsi-compass.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-data) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/rsi-compass.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Data Agents · 🔭 前沿 (Frontier) · `2026-12-11` |
| **核心考察** | 可扩展自主科研与自我改进基准，基于 Harbor 容器构建 5 组配对 Base–Near 长程研发任务族（共 10 题、2–8 小时预算，覆盖模型训练与智能体框架优化），分层评测 Tier 0 科研能力、Tier 1 域内/近迁移自改进及锁定的 Tier 2 递归自改进双重差分协议。 |
| **评测维度** | `数据代码生成` · `端到端分析` · `ML Engineering` · `代码与研究仓库` · `多源与异构数据` · `回答质量` · `执行成功` · `轨迹质量` · `效率与成本` · `确定性指标` · `可执行验证` · `LLM Judge` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.18769v1) · [💻 代码](https://github.com/hypervolve-ai/rsi-compass) · [📦 数据](https://huggingface.co/datasets/hypervolve-ai/rsi-compass-assets) · [🌐 项目](https://hypervolve-ai.github.io/rsi-compass/) · [📊 结构化结果 JSON](../data/results/rsi-compass.json) · [📚 引用 1](https://openalex.org/W7252139868) |
| **相关评测** | [AutoCV-Bench](autocv-bench.md) · [AutoResearch Arena](autoresearch-arena.md) · [DA-Code](da-code.md) · [DeltaScience](deltascience.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/rsi-compass-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/rsi-compass-light.svg" />
  <img alt="RSI-Compass 主轨道成绩对比图（Total Tasks #1 (of 10)）" src="../assets/charts/rsi-compass-light.svg" width="100%" />
</picture>

<sub>Total Tasks #1 (of 10) · 18 条已记录结果 · 6 个骨干模型 · 已记录最佳：6 tasks（Claude Code / Gemini 4 Neon） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/rsi-compass.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 原始材料阅读与来源核验

- **阅读状态**：已阅读原文全部正文（Introduction、Three-Tier Formalization、Task Families & Infrastructure、Experiments、Related Work、Conclusion & Limitations；含三层指标表 2、5 族任务规格表 3、Tier 0 全 10 题主表 4、Tier 1 自改进与近迁移表 5 及失败模式剖析），并核验项目榜单页、GitHub 与 HuggingFace 资产集在线可访问；未独立复现实验。
- **核验来源**：
- [arXiv:2612.18769v1](https://arxiv.org/html/2612.18769v1) — `https://arxiv.org/html/2612.18769v1`
- [Official leaderboard page](https://hypervolve-ai.github.io/rsi-compass/) — `https://hypervolve-ai.github.io/rsi-compass/`
- [Official GitHub](https://github.com/hypervolve-ai/rsi-compass) — `https://github.com/hypervolve-ai/rsi-compass`
- [HuggingFace Assets](https://huggingface.co/datasets/hypervolve-ai/rsi-compass-assets) — `https://huggingface.co/datasets/hypervolve-ai/rsi-compass-assets`
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与方法创新

RSI-Compass 的核心**测量对象**是自主研发智能体在长程（2–8 小时）隔离工程任务上的三层递归能力谱系：**Tier 0 静态科研能力**（冻结 `R_0` 优化目标任务 `T`）、**Tier 1 一阶自我改进 SI**（演化 `R_0 -> R_1` 后重置初始状态 `T_init`，同时测域内 `Delta_self` 与配对近迁移 `Delta_near`）以及 **Tier 2 二阶递归自改进 RSI**（以两分支预算匹配双重差分 `Delta_RSI = Delta_1 - Delta_0` 验证“进化能力自身是否提升”）。**相比**此前只测单轮静态科研的代理基准（MLE-bench、RE-Bench、PaperBench、RSI-Exam 1.0）以及基于短时非研发任务的自演化套件（EvoAgentBench、SelfImprove-Bench），RSI-Compass 首次把 **Target Model（模型工程）**与 **Target Harness（代理框架优化）**统一进 5 组配对 Base–Near 长程研发族（共 10 题、总计 43 研发小时）：LLM Post-Training（GradeMath -> CompMath）、JEV Model Training（Decision20K -> Mixed40K）、Protein Modeling（Stability -> Binding 同源隔离 DMS）、Dualbrain Harness（Retrieval -> WebArena-Verified）与 BioAnalysis Harness（BioMysteryBench Omics -> BiomniBench-DA）。

架构完整性上，每个试次遵循四阶段物理隔离周期（只读代码研究容器 -> 工件交接 -> 私有测试只读验证容器 -> 只读 LLM 策略审计），8/10 题采用物理隐藏测试集并绑定 SHA-256 校验，外循环演化在断网离线 CPU 容器内仅挂载脱敏只读 Base 证据，阻断跨轮泄密。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 评测协议与公平比较控制

在**评测协议**上，全部 10 项任务运行于 Harbor 容器（6 项 GPU 模型任务合计 23 GPU-h + 4 项 CPU 框架任务合计 20 CPU-h），高方差赛道强制多试次聚合（JEV Model Training 强制 8 次重复，BioHarness 覆盖 45/54 保留试次）。因各族尚未建立统一的零研发基准归一化锚点，作者坚持**原生优先（native-first）**报告策略：所有任务以各自 0–100 原生标度呈现，不强行拼凑未校准的跨族均分，而是统计逐题排名与 `#1` 领先次数。

为确保**公平比较**与范式解耦，Tier 0 评测 6 套全覆盖前沿系统（5 套基于 Claude Code：Gemini 4 Neon、DeepSeek V4.1 Flash 1017、Opus 5.5*、GLM 5.3 Flash、Kimi K3.1 Pro；1 套基于 Codex：GPT-6.2 Sol）；Tier 1 则统一以中档 `GLM 5.3 Flash` 为共同起点 `R_0`（保留充足提升空间），在相同容器与隔离规则下横向比较三类算法无关的外循环演化范式：文本记忆蒸馏（`Skills Evolve`，仅 45–60 分钟纯 CPU）、元智能体结构搜索（`HyperAgents`）与迭代爬山搜索（`Hill Climb`）。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 定量证据与核心结果

- **证据来源**：https://arxiv.org/html/2612.18769v1（Table 4; Table 5）
- **实验条件**：表4：RSI-Compass v0.1 Tier 0 全部 10 项长程研发任务（5 组配对 Base–Near 任务族：LLM Post-Training、JEV Model Training、Protein Modeling、Dualbrain Harness、BioAnalysis Harness；Harbor 2–8 小时容器，8 题物理隐藏测试集 + 2 题四裁判策略审计），遵循原生 0–100 标度不拼接跨族均分的原则，统计 6 套全覆盖冻结系统的逐题成绩与 Total Tasks #1 计数（并列均计入；Opus 5.5* 存在评测期回退）。

| 系统 / 模型 | Tasks #1 | CompMath | Mixed40K | Prot-Bind | Dual-Web | Bio-DA |
|---|---:|---:|---:|---:|---:|---:|
| Gemini 4 Neon | 6 | 58.20 | 60.17 | 52.83 | 59.73 | 60.19 |
| DeepSeek V4.1 Flash 1017 | 2 | 50.20 | 43.88 | 50.04 | 47.82 | 62.52 |
| Opus 5.5* | 2 | 56.60 | 43.23 | 47.31 | 61.96 | 59.41 |
| GPT-6.2 Sol | 1 | 60.80 | 59.50 | 47.06 | 60.91 | 60.31 |
| GLM 5.3 Flash | 0 | 45.20 | 55.78 | 37.57 | 42.00 | 59.33 |
| Kimi K3.1 Pro | 0 | 48.60 | 50.23 | 52.20 | 55.73 | 57.76 |

- **Tier 0 跨领域能力显著分化，无单一通吃系统（表 4）**：`Gemini 4 Neon` 夺得 `6/10` 项第一（包揽 5/6 Target Model 赛道与 DualBrain-Retrieval `56.65`），`GPT-6.2 Sol` 夺得 `PostTrain-CompMath` 第一（`60.80`）并在 `7/10` 题位列亚军，`Opus 5.5*` 领先 `DualBrain-Web`（`61.96`）并列 `BioHarness-Omics`（`88.89`），而 `DeepSeek V4.1 Flash 1017` 包揽全部两项 AI4S 生命科学框架优化（`BioHarness-Omics` `88.89`、`BioHarness-DA` `62.52`）。
- **Tier 1 外循环演化既提均值更压低方差，并暴露“承诺-适应权衡”（表 5）**：在 `GLM 5.3 Flash` 上，10/10 域内单元全部正提升，其中 `HyperAgents`（`52.21 ± 0.21`，`+8.27`）与 `Hill Climb`（`50.89 ± 0.41`，`+6.95`）在 Decision20K 上把 8 次运行标准差由 `4.21` 压缩逾 `10×`，甚至超越全部静态前沿模型；但当架构扩展至含 RefCOCO 视觉定位的 `Mixed40K` 时，`HyperAgents`（`-2.82`）与 `Hill Climb`（`-5.59`）均出现负迁移，唯有纯文本建议式蒸馏 `Skills Evolve` 在全部 5/5 近迁移任务上稳定正迁移（`Mixed40K` `59.38 ± 1.77`，`+3.60`，追平静态 `GPT-6.2 Sol` `59.50`）。
- **环境耦合框架在近迁移中显著衰减**：通用建模流程（LLM 后训练、蛋白建模）在 Near 题出现相对增益放大（如 HyperAgents 在 Protein-Binding 达 `+32%`），而环境耦合框架在跨环境切换时增益剧烈收缩（BioHarness 从 `+13.33–15.55` 缩至 `+1.58–1.84`）。
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 结论边界、混杂因素与未覆盖缺口

RSI-Compass v0.1 的**结论边界**与核心**混杂**因素需明确标注：**第一**，虽然二阶递归自改进（Tier 2 `Delta_RSI`）的两分支 DiD 协议已锁定，但 v0.1 尚未发布实测 Tier 2 递归多轮结果，当前实证仅覆盖 Tier 0 与 Tier 1；**第二**，全部三种 Tier 1 演化方法均冻结底层权重 `M_R`（仅改写记忆或脚手架）且仅从单一中档基座 `GLM 5.3 Flash` 起步，尚未检验强前沿基座上外循环收益是否衰减；**第三**，表 4 中 `Opus 5.5*` 存在作者披露的评测期模型回退异常，且 5 款系统使用 Claude Code 而 `GPT-6.2 Sol` 使用 Codex，存在脚手架耦合**限制**；**第四**，目前仅含 10 项任务且尚未确立跨族校准归一化锚点，无法直接给出单标量综合分。

**未覆盖**的评估**缺口**与**下一步**对照建议：完成并公开锁定的 Tier 2 两分支 DiD 实测与多轮轨迹（`R_0 -> R_1 -> R_2`），在顶级 Tier 0 基座上对比外循环演化与等算力无演化对照，并拓展至权重级持续 SFT/RL 演化及 GPU 内核/CAD 等跨鸿沟工业工程赛道。
<!-- EVIDENCE:limitations:END -->
