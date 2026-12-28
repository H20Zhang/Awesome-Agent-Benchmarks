# EvolvingResearch Benchmark

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-24` · [原始来源](https://arxiv.org/html/2612.41016v1)<br>
> **Kimi K3 · ReAct Harness — Overall (0–100): 78.46** (5 款前沿模型最高（Q 80.82，U 83.11，P 70.44；三轮均分 77.38±0.94）)；**GLM-5.3 · ReAct Harness — Overall (0–100): 77.28** (次席且在 Q（81.24）与混合场景（75.04）领先（P 仅 66.07）)<br>
> <sub>表2：EvolvingResearch 全部 150 项多轮深度研究任务（543 轮、共享 ReAct 脚手架、DeepSeek-V4-Pro-0813 主裁判），0–100 总体均分（Overall）。<em>主裁判 DeepSeek-V4-Pro 同为受测模型，依赖实时 Serper/Jina 检索，且首版仅测 5 款模型（未含 OpenAI/Gemini）。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](evolvingresearch.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-rag) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/evolvingresearch.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | RAG / Agentic Retrieval · 🔭 前沿 (Frontier) · `2026-12-24` |
| **核心考察** | 多轮动态需求深度研究基准（150 题、543 轮人工复核交互，覆盖深化、需求撤回、方向切换与混合四场景），分轮拆解持续需求满足度（Q）、新增需求满足度（U）与范围合规度（P），揭示 5.1–10.3 分多轮退化与 52.5–64.6 范围合规短板。 |
| **评测维度** | `推理密集检索` · `迭代式搜索` · `实时与变化语料` · `对话与长期历史` · `网页与实时搜索` · `回答质量` · `轨迹质量` · `鲁棒性与安全` · `LLM Judge` · `人工评估` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.41016v1) · [💻 代码](https://github.com/zjukg/EvolvingResearch) · [📊 结构化结果 JSON](../data/results/evolvingresearch.json) · [📚 引用 0](https://openalex.org/W7254494035) |
| **相关评测** | [GISA](gisa.md) · [MERRIN](merrin.md) · [EvoBrowseComp](evobrowsecomp.md) · [DeepResearch Bench II](deepresearch-bench-ii.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/evolvingresearch-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/evolvingresearch-light.svg" />
  <img alt="EvolvingResearch Benchmark 主轨道成绩对比图（Overall (0–100)）" src="../assets/charts/evolvingresearch-light.svg" width="100%" />
</picture>

<sub>Overall (0–100) · 15 条已记录结果 · 5 个骨干模型 · 已记录最佳：78.46（ReAct Deep Research Harness / Kimi-K3） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/evolvingresearch.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部 7 节正文（Introduction、Related Work、Problem Formulation、Benchmark Construction、Evaluation Protocol、Experiments、Conclusion）及附录 A–C（含数据集规模表 6、可测性条件表 7、作用域退出规则示例表 8、工具环境 C.1、三裁判敏感性表 9、三轮重复稳定性表 10 与 35 份报告 566 项人工-裁判一致性表 11），并核验官方 GitHub 仓库在线可访问；未独立复现实验。

[arXiv:2612.41016v1](https://arxiv.org/html/2612.41016v1) · [Official GitHub](https://github.com/zjukg/EvolvingResearch)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

EvolvingResearch Benchmark 的核心测量对象是**深度研究智能体在多轮演进用户需求下的动态适应能力**——即当用户在连续研究会话中不断深化追问、撤回既有要求、切换或回切研究方向时，智能体能否在每一轮完整报告中同时维持仍然有效的历史要求、满足本轮新增或重新激活的要求，并彻底停止已退出作用域的工作。

- **需求图演化与四类真实场景**：基于单轮深度研究基准 DRACO 构造，每个任务由带状态转换的需求图驱动，支持 `Deepen`（沿推进边激活后续需求）、`Switch`（挂起旧方向并切入新方向）、`Withdraw`（永久废弃指定需求）与 `Resume`（重新激活曾被挂起的方向）四类基本操作（表 1）。全集包含 **150 项多轮任务、543 轮人工复核交互**（平均 3.62 轮/题），划分为**深化（Deepening，29 题/72 轮）**、**需求撤回（Requirement withdrawal，39 题/94 轮）**、**方向切换（Direction switching，32 题/127 轮）**与固定五轮的**混合（Mixed，50 题/250 轮）**四类场景（表 6），每轮转移均满足明确的可测性条件（表 7）并附带逐轮动态生成的量规条目与作用域退出规则（表 8）。
- **三维分轮解耦指标**：每轮完整报告独立计算三项 0–100 指标：**持续需求满足度（Q）**检验先前仍有效的条目是否被保持，**新增需求满足度（U）**检验本轮新激活或重新恢复的条目是否达成，**范围合规度（P）**检验模型是否遵守显式退出规则而不继续输出已撤回或已挂起的内容；基准总分 `Overall` 为四类场景均分的等权平均。
- **相比既有基准**：相比仅评估单轮一次性报告写作的 [DeepResearch Bench](deepresearch-bench.md)、[DeepResearch Bench II](deepresearch-bench-ii.md)、[DRBench Pro](drbench-pro.md) 与 [LiveDRBench](livedrbench.md)，EvolvingResearch 首次将多轮需求变更形式化为带动态量规与显式退出规则的逐轮对照协议；其单轮 vs 多轮对照实验（图 3）直接证明，同一最终任务在多轮演进（MT）下比单轮新鲜会话（ST）低 5.14–10.27 分，而每轮附带扁平化完整当前查询（MT+FQ）即可将差距收窄至 0.50–2.25 分，证明瓶颈并非多轮形式本身，而是跨轮需求状态追踪与范围更新失效。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

EvolvingResearch 通过共享 ReAct 工具环境、预定义统一查询序列与多重裁判效度审计，控制了工具差异与交互分叉带来的混杂。

- **统一脚手架与交互边界**：五款前沿模型（`Kimi K3`、`GLM-5.3`、`DeepSeek-V4-Flash-0731`、`DeepSeek-V4-Pro-0813`、`Claude Sonnet 5`）全部在 150 题上运行同一 ReAct 脚手架，配置完全一致的系统提示词、1M 词元上下文上限、各自最高推理档位，以及统一工具集：Serper `web_search`（默认前 10 条）、Jina Reader `web_fetch`（由被测模型自身按提示抽取摘要）与单次 60 秒超时的 `python_interpreter`（附录 C.1）。每轮将预定义的用户新指令追加至完整执行历史与既有报告之后，要求在每轮输出覆盖当前全部生效要求的完整研究报告。
- **裁判协议、人工效度与重跑稳定性**：主裁判 `DeepSeek-V4-Pro-0813` 以温度 0、关闭思考模式对每轮内容条目与范围退出规则独立判定 5 次并取条目级多数票。附录 C.2 以 `GPT-5.6 Luna`（相对主裁判 Spearman 相关 1.00）和 `DeepSeek-V4-Flash-0731`（Spearman 0.90）检验跨裁判稳健性（表 9）；附录 C.3 对四款模型各完整重跑三次（含实时重搜），总体均分样本标准差均低于 1.0 分（表 10：`Kimi K3` 77.38±0.94、`GLM-5.3` 77.11±0.15、`DeepSeek Flash` 75.48±0.75、`DeepSeek Pro` 73.30±0.48）；附录 C.4 组织 35 名标注员投入 160.2 人时对 35 份报告共 566 条目进行双盲人工复核，标注员间一致性 92.76%，主裁判与人工一致率达 **86.66%**（Macro-F1 0.860，表 11）。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表2：EvolvingResearch 全部 150 项多轮深度研究任务（543 轮人工复核交互：深化 29 题/72 轮、需求撤回 39 题/94 轮、方向切换 32 题/127 轮、混合 50 题/250 轮），统一 ReAct 脚手架（Serper web_search + Jina Reader web_fetch + 60 秒 python_interpreter，1M 上下文、最高推理档位），主裁判 DeepSeek-V4-Pro-0813 温度零 5 次多数投票，报告 0–100 分制下的总体均分（Overall）、持续需求满足度（Q）、新增需求满足度（U）、范围合规度（P）及四类场景得分。

| 模型 | Overall | Q | U | P | Deepening | Withdrawal | Switching | Mixed |
|---|---|---|---|---|---|---|---|---|
| Kimi K3 | 78.46 | 80.82 | 83.11 | 70.44 | 81.37 | 82.47 | 75.43 | 74.57 |
| GLM-5.3 | 77.28 | 81.24 | 82.84 | 66.07 | 78.65 | 82.31 | 73.13 | 75.04 |
| DeepSeek-V4-Flash | 75.50 | 78.78 | 80.94 | 65.37 | 77.34 | 79.01 | 71.28 | 74.37 |
| DeepSeek-V4-Pro | 72.97 | 75.31 | 75.43 | 67.15 | 71.65 | 77.40 | 70.01 | 72.80 |
| Claude Sonnet 5 | 71.01 | 73.24 | 74.19 | 64.64 | 73.08 | 74.33 | 66.67 | 69.96 |

五款受测前沿模型的总体得分集中在 **71.01–78.46**，呈现显著且不均衡的演进适应短板：`Kimi K3`（78.46）与 `GLM-5.3`（77.28）领跑，但细粒度拆解（表 2–5）揭示了三大系统性失效。第一，**范围合规（P）是全部模型的共同短板**：五款模型的 P 值仅 64.64–70.44，显著低于内容维度的 Q（73.24–81.24）与 U（74.19–83.11），且在方向切换与混合场景下 P 更是跌至 **52.49–64.64**（表 3），表明智能体极难停手，常在报告中残留已被撤回或暂停的旧板块。第二，**深化追问导致既有要求大幅滑坡**：表 4 显示深化轮次使持续需求得分绝对下降 **10.40–18.75 分**（相对降幅 12.46%–24.16%）。第三，**方向回切出现显著恢复退化**：表 5 显示此前已经满足的需求在挂起后重新恢复时，有 **12.73%–20.57%** 的条目再次失守（`Kimi K3` 12.73%、`DeepSeek Pro` 20.57%）。此外，各维度最强模型并不重合——`GLM-5.3` 在 Q（81.24）与混合场景（75.04）第一，而 `Kimi K3` 在 U（83.11）、P（70.44）及三类单场景领先。

[arXiv:2612.41016v1](https://arxiv.org/html/2612.41016v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

EvolvingResearch 首次以需求图状态机与三维分轮指标量化了深度研究智能体的动态需求适应缺口，但其裁判耦合、实时网页环境与交互形式仍界定了结论边界。

- **边界与混杂**：主裁判 `DeepSeek-V4-Pro-0813` 同时是被测模型之一，虽有 `GPT-5.6 Luna` 与 `DeepSeek-V4-Flash` 跨裁判排序验证（表 9 显示绝对分在三裁判间可相差 7–10 分，且 `DeepSeek-V4-Pro` 与 `Claude Sonnet 5` 在 Flash 裁判下交换第 4/5 名），跨模型微小分差仍受裁判偏好影响；评测依赖实时 Serper 与 Jina Reader 在线检索，网页漂移与抓取失败会影响跨时间可复现性；采样参数在 `Claude Sonnet 5`（API 默认）与其他四款模型（temperature=1.0、top-p=0.95）间未完全一致；且受多轮深度研究算力成本限制，首版仅覆盖 5 款模型，尚未纳入 OpenAI GPT-5.6/GPT-6 与 Google Gemini 家族。
- **未覆盖缺口与下一步**：当前协议采用预定义固定查询序列以保证公平对照，因此尚未覆盖主动澄清追问、冲突需求协商、增量局部修订（而非每轮重写整份报告）以及引用溯源/事实核验精度与工具调用词元成本核算；下一步控制应在离线冻结检索快照或同步时间窗口下扩展 OpenAI/Gemini 模型族对比，并引入成本-适应度帕累托前沿与引用核验联合评测。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.41016v1](https://arxiv.org/html/2612.41016v1) · [Official GitHub](https://github.com/zjukg/EvolvingResearch)
