# OpenPhysics-Bench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-11` · [原始来源](https://arxiv.org/html/2612.18501v1)<br>
> **GPT-6.2 Astra · Codex CLI — Full 50-Task Mean Score (0–100): 50.9** (20 配置最高（95% CI 43.6–58.5，Lite 63.2，30/41 开放题 L3+）)；**Claude Fable 5.2 · Claude Code — Full 50-Task Mean Score (0–100): 45.9** (非 OpenAI 最高（GPT-6.2 Sol 46.8；Gemini 4 Neon 41.4）)<br>
> <sub>表4：OpenPhysics-Bench Full 50 题（41 项开放问题 + 9 项复现，6 小时 Harbor 预算），里程碑封顶 0–100 均分。<em>18/20 配置每题仅运行 1 次且原生脚手架与搜索端点随厂商变化；任务聚焦可程序化验证的理论与计算物理。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](openphysics-bench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-data) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/openphysics-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Data Agents · 🔭 前沿 (Frontier) · `2026-12-11` |
| **核心考察** | 前沿开放物理问题自主科研基准，覆盖 7 大物理子领域的 50 项任务（41 项未解开放问题 + 9 项复现）与程序化验证器（Lean 4、SAT/LRAT、区间/精确算术、优化证书）及 L0–L4 里程碑标度（0–100），在 1,200 次 6 小时运行中横评 20 套模型-框架配置（GPT-6.2 Astra + Codex 最高 50.9），并产出 35 项独立核验的新物理发现。 |
| **评测维度** | `数据代码生成` · `端到端分析` · `统计与因果` · `网页与实时搜索` · `代码与研究仓库` · `回答质量` · `执行成功` · `效率与成本` · `确定性指标` · `可执行验证` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.18501v1) · [💻 代码](https://github.com/OpenRSI-Foundation/openphysics-bench) · [📦 数据](https://huggingface.co/datasets/OpenPhysics-Bench/openphysics-bench) · [🌐 项目](https://openrsi.foundation/openrsi-physics/) · [📊 结构化结果 JSON](../data/results/openphysics-bench.json) · [📚 引用 2](https://openalex.org/W7251589597) |
| **相关评测** | [AI4Sci-Bench](ai4sci-bench.md) · [FEAL](feal.md) · [LiveGeneBench](livegenebench.md) · [HEP-Ex-Bench](hep-ex-bench.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/openphysics-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/openphysics-bench-light.svg" />
  <img alt="OpenPhysics-Bench 主轨道成绩对比图（Full 50-Task Mean Score (0–100)）" src="../assets/charts/openphysics-bench-light.svg" width="100%" />
</picture>

<sub>Full 50-Task Mean Score (0–100) · 26 条已记录结果 · 20 个骨干模型 · 已记录最佳：50.9（Codex CLI 0.166.0 / GPT-6.2 Astra） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/openphysics-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 原始材料阅读与来源核验

- **阅读状态**：已阅读原文全部正文及图表（含 50 题清单表 1、验证器演进案例表 2、20 配置详情表 3、Full/Lite 与里程碑主表 4、排序稳健性表 5、效率/瓶颈分析及 35 项新物理发现独立核验），并核验实时榜单页、GitHub 与 HuggingFace 门控集在线可访问；未独立复现实验。
- **核验来源**：
- [arXiv:2612.18501v1](https://arxiv.org/html/2612.18501v1) — `https://arxiv.org/html/2612.18501v1`
- [Official live leaderboard](https://openrsi.foundation/openrsi-physics/) — `https://openrsi.foundation/openrsi-physics/`
- [Official GitHub](https://github.com/OpenRSI-Foundation/openphysics-bench) — `https://github.com/OpenRSI-Foundation/openphysics-bench`
- [HuggingFace Dataset (gated)](https://huggingface.co/datasets/OpenPhysics-Bench/openphysics-bench) — `https://huggingface.co/datasets/OpenPhysics-Bench/openphysics-bench`
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与方法创新

OpenPhysics-Bench 的核心**测量对象**是自主 AI 科研智能体在**最优解未知的物理学前沿开放问题**上取得可程序化验证的真实科学进展的能力。**相比**此前静态物理问答（TPBench、CritPt、TheoPhysEval）、已知答案科研复现（PaperBench、SciCode）或纯 LLM 裁判开放题（OpenProblemBench），OpenPhysics-Bench 在 7 大物理子领域（量子信息与纠错码、凝聚态与统计物理、堆积/泡沫与球面几何、经典动力学与数学物理等）精选 50 项任务（41 项未解开放问题 + 9 项经典复现，另设 20 题 Lite 子集），为每道题冻结评测前的文献科研参考线（research reference）与专家核定的突破目标，并配套严格程序化验证器（精确算术、区间算术、优化证书、SAT/LRAT 证明、Lean 4 形式验证等）。

评分体系结合五级离散里程碑（L0 有效提交=10、L1 基础解=15、L2 追平参考=20、L3 超越参考封顶=50、L4 达成预设突破=100）与单调连续插值。为杜绝验证器作弊（reward hacking），全部 50 题经 43 位物理学家提交 95 份书面专家评审、通过 `1,482` 条对抗与回归验证用例（含 `1,066` 条无效/对抗提交）加固，并对全部运行轨迹实施文献截止期与约束合规审计。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 评测协议与公平比较控制

在**评测协议**上，全部任务封装为 Harbor 容器，统一配置 `6 小时` 墙钟预算、`8 CPU` 核心与 `30 GB` 内存（12 小时启动的个别配置按 6 小时截断计分），允许智能体自由调用本地计算工具、程序化验证器及合规学术文献检索；终态提交在干净隔离环境中用原始冻结验证器独立重验。共执行 `1,200` 次自主科研运行（`GPT-6.1 Sol` 与 `Hy4` 每题重复 3 次以测方差，其余 18 套每题 1 次）。

为保证跨体系**公平比较**与稳健性检验，作者为 20 款模型配对各自最高推理档位与原生代码框架（Codex CLI、Claude Code、Antigravity CLI、Grok Build），并在表 5 验证了 10 种替代加权/子集方案下的排序相关性（如仅计 41 项开放题 Spearman `ρ = 0.998`、剔除内部参考题 `ρ = 0.998`、等子域权重 `ρ = 0.994`），同时公布 95% 子域分层自助法置信区间与每题 API 成本前沿。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 定量证据与核心结果

- **证据来源**：https://arxiv.org/html/2612.18501v1（Table 4）
- **实验条件**：表4：OpenPhysics-Bench 全集 50 题（41 项开放问题 + 9 项复现，7 大物理子领域，Harbor 容器 6 小时 / 8 CPU / 30 GB 预算，配对原生代码框架与网页搜索，0–100 里程碑封顶评分：L2 参考线=20、L3 改进封顶=50、L4 科研目标=100；总计 1,200 次运行），报告 Full 50 题均分、95% 置信区间、Lite 20 题均分及开放/复现里程碑达成数。

| 系统 / 模型 | Runs | Full | Lite | Open L2+ | Open L3+ | Open L4 |
|---|---:|---:|---:|---:|---:|---:|
| GPT-6.2 Astra | 50 | 50.9 | 63.2 | 38 | 30 | 10 |
| GPT-6.2 Sol | 50 | 46.8 | 59.7 | 37 | 25 | 10 |
| Fable 5.2 | 50 | 45.9 | 57.5 | 38 | 27 | 10 |
| Opus 5.5 | 50 | 42.0 | 53.3 | 36 | 25 | 10 |
| GPT-6.1 Sol | 150 | 41.8 | 52.8 | 36.7 | 25.3 | 7.7 |
| Gemini 4 Neon | 50 | 41.4 | 58.4 | 35 | 23 | 8 |
| GPT-6.1 Terra | 50 | 38.6 | 49.5 | 35 | 22 | 7 |
| Sonnet 5.5 | 50 | 37.0 | 45.3 | 35 | 25 | 6 |
| Gemini 4 Carbon | 50 | 35.2 | 49.6 | 33 | 22 | 6 |
| Gemini 4 Hydrogen | 50 | 31.8 | 41.5 | 32 | 22 | 5 |
| Kimi K3.1 Pro | 50 | 27.1 | 33.9 | 28 | 14 | 5 |
| MiniMax M4 | 50 | 26.6 | 33.3 | 30 | 18 | 6 |
| Grok 4.7 | 50 | 24.7 | 31.1 | 30 | 15 | 5 |
| Haiku 5.5 | 50 | 22.8 | 29.3 | 27 | 14 | 3 |
| Hy4 | 150 | 21.3 | 26.3 | 27.3 | 12.3 | 2.7 |
| GPT-6 Luna | 50 | 20.7 | 24.9 | 24 | 11 | 3 |
| DeepSeek V4.1 Flash | 50 | 20.7 | 23.1 | 24 | 11 | 4 |
| GLM 5.3 | 50 | 19.1 | 21.4 | 26 | 11 | 1 |
| MiniMax M3.1 Flash | 50 | 17.8 | 24.0 | 19 | 8 | 3 |
| Nemotron 3 Ultra | 50 | 6.1 | 7.8 | 2 | 1 | 1 |

- **三大闭源实验室占据前十，开源与中端模型存在明显断层**：`GPT-6.2 Astra + Codex` 以 Full `50.9`（Lite `63.2`，30/41 开放题达 L3+、10 题达 L4）领跑，`GPT-6.2 Sol`（`46.8`，`$28.72`/题）与 `Claude Fable 5.2`（`45.9`）紧随其后；OpenAI、Anthropic 与 Google 囊括全部前十名（均 `>31` 分），其余 10 款模型均低于 `28` 分（`Kimi K3.1 Pro` `27.1`、`MiniMax M4` `26.6`、`DeepSeek V4.1 Flash` `20.7` 仅 `$1.84`/题，`Nemotron 3 Ultra` 仅 `6.1`）。
- **证明与认证计算显著强于新构型与优化**：智能体在认证计算（`58.0%`）与严格证明（`54.0%`）上突破参考线的比例远高于新构型发现（`36.9%`）与优化（`37.5%`，L4 仅 `7.3%`）；在 6 套头部系统中，`78%` 的首次突破发生在第 1 小时内，成本与得分仅呈中等相关（Spearman `ρ = 0.43`），尚无任何代理以低于 `$12`/题的成本达到 `25+` 分。
- **产出 35 项独立核验的新物理科学发现**：汇总全部运行并经独立代码重验与文献比对后确认 35 项新成果，包括在 Grassl 量子纠错码表中新增 19 项改进（其中 7 项确定最优码距）、区间算术严格证明 6 条先前数值存疑的三体周期轨道、构造 134 球低密度严格阻塞堆积（`0.2516`）以及用 5 个等值正电荷构造至少 18 个平衡点打破麦克斯韦猜想（`16`）。
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 结论边界、混杂因素与未覆盖缺口

OpenPhysics-Bench 的**结论边界**与主要**混杂**因素集中在四点：**第一**，全部 50 题均限于可用 CPU 确定性程序化验证的理论与数学物理问题（8 CPU 核心、无 GPU 模拟），尚未覆盖实验物理数据采集或大规模数值 PDE/分子动力学前沿；**第二**，20 套配置绑定各自厂商代码框架与差异化网页搜索端点，且 18/20 配置每题仅运行 1 次，模型本身推理能力、脚手架搜索质量与单次随机方差彼此交织，形成横向比较**限制**；**第三**，表 1 中 9 项任务的参考线由作者在试跑阶段生成（Internal/Mixed），尽管表 5 证实剔除这 9 题后 Spearman 仍高达 `0.998`，但持续记录被刷新的开放题需要滚动重标 L2/L4 锚点；**第四**，HuggingFace 任务集采取门控访问以防污染。

**未覆盖**的评估**缺口**与**下一步**对照建议：在统一共享脚手架下对头部模型做固定框架与关闭网页搜索消融，为所有前列系统补齐多随机种子重复运行以收敛 95% 置信区间，并逐步向实验数据分析、GPU 科学计算与自主提出物理问题方向扩展。
<!-- EVIDENCE:limitations:END -->
