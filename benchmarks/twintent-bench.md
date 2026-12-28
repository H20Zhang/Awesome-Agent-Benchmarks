# TwIntent-Bench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-23` · [原始来源](https://arxiv.org/html/2612.39366v1)<br>
> **Claude Code MCP · Claude Haiku 5.5 — Intent Accuracy Macro Avg (%): 89.0%** (17 款模型第一（All-Three 79.5%，Task Success 88.4%；Sonnet 5.5 Task Success 89.3%）)；**GLM-5.3-Flash — Intent Accuracy Macro Avg (%): 84.9%** (开源模型第一（All-Three 76.6%，Task Success 85.8%；B dis. 仅 43.2%）)<br>
> <sub>表 2：TwIntent-Bench 主测试集（742 条多模态意图 × 3 措辞 = 2,226 项，17 款模型），首次决策意图准确率宏平均（%）。<em>闭源模型经 Claude Code MCP 运行而开源模型直连，各模型音视频直读能力不一，且数据与代码截至 v1 尚未公开发布。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](twintent-bench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-tool) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/twintent-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Tool-Use & Enterprise Workflows · 🔭 前沿 (Frontier) · `2026-12-23` |
| **核心考察** | 结合 262 个开源 MCP 服务器（2,644 工具）与 225 对单属性孪生干扰工具的多模态意图路由基准，覆盖 742 条意图 × 3 种日常措辞（2,226 题）与四类决策；17 款模型间接措辞全员掉分 2.8–14.3 点，三措辞全对率均低于 80%。 |
| **评测维度** | `函数与 API 调用` · `MCP 与多工具编排` · `业务规则与合规执行` · `多轮用户协同交互` · `对话与长期历史` · `多模态与 GUI` · `多源与异构数据` · `执行成功` · `轨迹质量` · `鲁棒性与安全` · `确定性指标` · `可执行验证` · `LLM Judge` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.39366v1) · [📊 结构化结果 JSON](../data/results/twintent-bench.json) · [📚 引用 0](https://openalex.org/W7254267266) |
| **相关评测** | [MultiVerse](multiverse.md) · [Thinkingbox](thinkingbox.md) · [CRM-Agent-Bench](crm-agent-bench.md) · [CareCall-Bench](carecall-bench.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/twintent-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/twintent-bench-light.svg" />
  <img alt="TwIntent-Bench 主轨道成绩对比图（Intent Accuracy Macro Avg (%)）" src="../assets/charts/twintent-bench-light.svg" width="100%" />
</picture>

<sub>Intent Accuracy Macro Avg (%) · 24 条已记录结果 · 17 个骨干模型 · 已记录最佳：89%（Claude Code MCP / Claude Haiku 5.5） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/twintent-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部正文（Introduction、Benchmark Construction & Twin Tools、Simulated Execution、Experimental Setup、Main Results、Distractor & Phrasing Ablations、Cross-Benchmark Analysis 与 Limitations）及全部核心表格（含基准对比表 1、主结果表 2、干扰器消融表 3、输入模态表 4、跨基准对比表 5、四类决策表 6、误调工具率表 7、推理模式表 8 与属性/规模分析表 9–10）；作者声明后续公开数据与代码，截至 v1 尚无公开仓库链接，未独立复现实验。

[arXiv:2612.39366v1](https://arxiv.org/html/2612.39366v1)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

TwIntent-Bench 以**多模态工具接地场景下，代理面对日常间接措辞与单属性孪生干扰工具（twin-tool distractors）时的首次意图路由决策与端到端执行准确率**为测量对象，系统检验模型在数十个真实 MCP 与内置工具并存时，能否准确分辨应当调用工具（A）、承认无法满足（B）、直接作答（C）还是提出澄清追问（D），而不会被仅差一项细微属性的“孪生工具”诱骗盲调。

- **真实 MCP 工具库、225 对孪生干扰与三措辞多模态测试集**：基准收集来自 **262 个固定版本开源 MCP 服务器**的 **2,644 个真实工具**与 **11 套主流代理脚手架**的 **160 个内置工具**（每题平均暴露 **66.2 个候选工具**），归类为 777 个功能簇并精确配对出 **225 对仅在 7 项属性之一存在差异的孪生工具**（输入类型、输出类型、方向、结果形式、动作、操作对象、位置；测试集含 80 组有序对）。测试集覆盖 **742 条核心意图 × 3 种措辞（Explicit 显式、Natural 自然、Indirect 间接）= 2,226 条样本**，横跨 4 类决策（A 调工具、B 不可满足、C 直接回答、D 追问澄清）与 4 种模态（58% 含来自公开数据集的图像/视频/音频附件，其余为文本），并构建代码模拟世界配合 `Qwen3.8-Flash-Next` 用户模拟器支持多轮执行评分。
- **相比既有基准**：相比主要依赖显式技术指令或合成函数库的 [BFCL](bfcl.md)、[ToolSandbox](toolsandbox.md)、[MCP-Atlas](mcp-atlas.md)、[MCP-Universe](mcp-universe.md) 与 [MultiVerse](multiverse.md)，TwIntent-Bench 首次将**开源真实 MCP 孪生工具干扰**、**同一意图的三级日常措辞配对**与**多模态四分类路由决策（含拒答与澄清）**结合起来，并实证展示其在“有孪生干扰但无合格工具（B dis.）”样本上能有效区分已有基准趋于饱和的开源前沿模型。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

TwIntent-Bench 在统一 2,226 项三措辞配对集与代码模拟执行环境上评估 **17 款前沿与开源多模态模型**，同时通过孪生替换消融、推理开关对照与跨基准相关性分析检验评测信号的独立性。

- **17 款模型口径与双核心指标**：评测涵盖 2 款闭源模型（`Claude Haiku 5.5`、`Claude Sonnet 5.5`，通过 Claude Code MCP 接入）与 15 款开源模型（`GLM-5.3-Flash`、`DeepSeek-V4.1-Flash`、`Gemma-4-31B`、`Nemotron-3.5-Super`、`Kimi-K3.1-Pro`、`Qwen3.6-35B-A3B`、`Qwen4-35B-A3B`、`Qwen3.8-Flash-Next`、`Qwen3.8-27B`、`Qwen3.5-9B`、`Gemma-4-26B-A4B`、`Muse-Glimmer-30B`、`Gemma-4-12B`、`Gemma-4-E4B`、`Nemotron-3-Nano-Omni`，直连温度 0、关闭或最小推理）。主表（表 2）同步报告首次决策意图准确率宏平均（`Macro Avg`）、同一意图三种措辞全部答对的严格一致性（`All-Three`）、分措辞准确率（Explicit / Natural / Indirect）及多轮模拟执行后的 `Task Success`。
- **消融与模态控制**：表 3 替换孪生干扰工具后意图准确率显著上升，但显式到间接措辞的掉分缺口仍大部分保留；表 4 透明披露各模型的原生媒体直读能力（仅 `Nemotron-3-Nano-Omni`、`Gemma-4-12B` 与 `Gemma-4-E4B` 支持原生音频直读，闭源与部分开源模型通过文件路径提示调用工具）；表 8 验证开启深度推理虽提升平均意图准确率，却几乎无法缩小显式与间接措辞间的差距。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表 2：TwIntent-Bench 主测试集（742 条多模态意图 × 3 种措辞风格 = 2,226 条测试项，平均 66.2 个真实 MCP/内置候选工具并含单属性孪生干扰工具），评估 17 款模型（2 款闭源经 Claude Code MCP、15 款开源直连 T=0 关闭/最小推理），报告首次决策意图准确率宏平均（Macro Avg %）、三措辞全对率（All-Three %）、分措辞准确率（Explicit / Natural / Indirect %）及端到端任务成功率（Task Success %）。

| 模型 | Macro Avg (%) | All-Three (%) | Explicit (%) | Natural (%) | Indirect (%) | Task Success (%) |
|---|---|---|---|---|---|---|
| Claude Haiku 5.5 | 89.0 | 79.5 | 90.6 | 88.5 | 87.8 | 88.4 |
| Claude Sonnet 5.5 | 86.1 | 76.7 | 89.0 | 85.9 | 83.5 | 89.3 |
| GLM-5.3-Flash | 84.9 | 76.6 | 87.4 | 85.8 | 81.6 | 85.8 |
| DeepSeek-V4.1-Flash | 82.7 | 71.4 | 86.1 | 82.5 | 79.5 | 82.5 |
| Gemma-4-31B | 80.9 | 71.9 | 82.4 | 81.1 | 79.2 | 85.8 |
| Nemotron-3.5-Super | 79.8 | 68.9 | 83.5 | 79.1 | 76.8 | 80.2 |
| Kimi-K3.1-Pro | 78.7 | 69.2 | 81.8 | 78.5 | 75.6 | 81.0 |
| Qwen3.6-35B-A3B | 78.4 | 67.5 | 82.1 | 78.1 | 75.1 | 81.0 |
| Qwen4-35B-A3B | 77.9 | 64.5 | 83.4 | 77.5 | 72.8 | 78.0 |
| Qwen3.8-Flash-Next | 73.3 | 57.2 | 76.9 | 74.4 | 68.6 | 76.6 |
| Qwen3.8-27B | 72.9 | 61.8 | 75.9 | 72.8 | 69.9 | 79.1 |
| Qwen3.5-9B | 72.4 | 57.9 | 77.8 | 75.6 | 63.8 | 75.2 |
| Gemma-4-26B-A4B | 68.6 | 55.8 | 70.8 | 67.8 | 67.1 | 78.7 |
| Muse-Glimmer-30B | 68.0 | 55.0 | 71.8 | 68.6 | 63.6 | 76.7 |
| Gemma-4-12B | 67.9 | 54.8 | 72.5 | 67.8 | 63.4 | 79.2 |
| Gemma-4-E4B | 63.1 | 51.0 | 68.2 | 63.5 | 57.8 | 81.2 |
| Nemotron-3-Nano-Omni | 50.8 | 30.1 | 56.5 | 53.6 | 42.2 | 51.5 |

表 2、表 6 与表 7 揭示了三项关键瓶颈：第一，**所有 17 款模型在间接日常措辞下均稳定掉分（降幅 2.8–14.3 个百分点），三措辞全对率均低于 80%**——`Claude Haiku 5.5` 首次意图宏平均居首（**89.0%**，All-Three **79.5%**），`Claude Sonnet 5.5` 在端到端任务成功率上略高（**89.3%** vs 88.4%，宏平均 86.1%），开源阵营由 `GLM-5.3-Flash`（84.9% / All-Three 76.6%）与 `DeepSeek-V4.1-Flash`（82.7%）领跑；第二，**孪生干扰下的不可满足拒答（B dis.）成为最大滑铁卢**——表 6 显示模型面对“有近似孪生工具但实际无可用工具”的 128 条不可满足项时，首次意图准确率断崖式暴跌（`Claude Haiku 5.5` 72.1%、`Claude Sonnet 5.5` 66.1%、`GLM-5.3-Flash` 43.2%、`Kimi-K3.1-Pro` 31.5%、`Qwen3.8-Flash-Next` 仅 **26.3%**）；第三，**过度调工具（高 FPR）普遍存在**——表 7 表明在无需调用工具的样本上，17 款模型的误调用率介于 **7.8% 至 39.6%**，证明模型往往受表面工具名吸引而盲目触发孪生工具。

[arXiv:2612.39366v1](https://arxiv.org/html/2612.39366v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

TwIntent-Bench 巧妙利用真实开源 MCP 孪生工具与三措辞配对暴露了多模态意图路由的隐蔽脆性，但预计算模拟环境、脚手架与模态输入不对称以及待开放数据限制了即刻外部复现。

- **边界与混杂**：全部工具执行均运行在预计算代码模拟世界而非真实在线 MCP 服务；`Qwen3.8-Flash-Next` 同时参与请求生成与模拟用户对话，可能对 Qwen 家族语言分布产生细微同源耦合；2 款闭源模型通过 `Claude Code` MCP 脚手架运行而 15 款开源模型直接调用，构成闭源与开源间的系统性脚手架差异；表 4 显示各模型原生接收视频/音频的能力并不一致（未原生支持模态的模型退化为接收文件路径提示并经工具访问）；截至 v1 尚仅发布论文全文，公开代码、数据集与运行日志仍在释放途中。
- **未覆盖缺口与下一步**：基准仅覆盖英语单用户场景，未纳入多语种日常间接表达、实时可变外部状态 MCP 服务、安全/隐私越权决策或显式推理成本-准确率对比；下一步控制应在公开数据与评测代码后，将闭源与开源模型统一在同一 MCP 脚手架和一致媒体接入协议下复测，并引入独立非 Qwen 用户模拟器验证家族无关性。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.39366v1](https://arxiv.org/html/2612.39366v1)
