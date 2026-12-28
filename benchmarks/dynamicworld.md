# DynamicWorld

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-18` · [原始来源](https://arxiv.org/html/2612.29976v1)<br>
> **OS-native · GPT-5.4 — Overall SR (%): 78.4%** (全场最高（142 次调用、2.5M 词元，Timely 88.9%、Info 61.9%）)；**OS-native · Gemini 3.5 Flash — Overall SR (%): 73.9%** (次席（170 次调用、4.5M 词元，Routine 100.0%）)；**MobileClaw · Gemini 3.5 Flash — Overall SR (%): 51.9%** (非 OS-native 基线最高（341 次调用、5.2M 词元；MobileWorld 44.3%）)<br>
> <sub>表 2：DynamicWorld 全集 88 项并发动态任务（16 场景、18 款 GUI+AppFunctions 应用、540 项窗口检查），3 次运行总成功率均值（%）。<em>OS-native 可直接调用 Android AppFunctions 与系统通知流，与纯 GUI 的 MobileWorld/MobileClaw 属系统级架构对比；用户模拟由 Gemini 3.5 Flash 驱动。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](dynamicworld.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-gui) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/dynamicworld.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Computer-Use & GUI Agents · 🔭 前沿 (Frontier) · `2026-12-18` |
| **核心考察** | 面向并发多任务动态演化的 Android 生命周期基准，在 18 款 GUI+AppFunctions 双接口应用上构建 16 个时间轴场景、88 项动态任务与 540 项窗口检查（69 题中途状态变更），揭示 OS-native 架构（78.4%）显著领先纯 GUI/记忆架构（21.2–51.9%）。 |
| **评测维度** | `移动端 GUI 操控` · `跨应用工作流` · `环境状态核验` · `动态界面与安全鲁棒` · `长程多步界面规划` · `对话与长期历史` · `多模态与 GUI` · `多源与异构数据` · `执行成功` · `轨迹质量` · `效率与成本` · `确定性指标` · `可执行验证` · `LLM Judge` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.29976v1) · [💻 代码](https://github.com/FreedomIntelligence/OSNativeAgent) · [🌐 项目](https://qiming-zhu.github.io/OSNativeAgent-trajectories/) · [📊 结构化结果 JSON](../data/results/dynamicworld.json) · [📚 引用 0](https://openalex.org/W7253787702) |
| **相关评测** | [ProSeek-Bench](proseek-bench.md) · [DuplexGUI](duplexgui.md) · [OSWorld 2.0](osworld-2.md) · [PhoneBench](phonebench.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/dynamicworld-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/dynamicworld-light.svg" />
  <img alt="DynamicWorld 主轨道成绩对比图（Overall Task Success (%)）" src="../assets/charts/dynamicworld-light.svg" width="100%" />
</picture>

<sub>Overall Task Success (%) · 9 条已记录结果 · 3 个骨干模型 · 已记录最佳：78.4%（OS-native (AppFunctions + GUI) / GPT-5.4） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/dynamicworld.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部正文章节（Introduction、Related Work、DynamicWorld Benchmark、OS-Native Agent Architecture、Experiments 含表 2 主结果与表 3 架构消融、Discussion & Limitations）及附录细节，并核验官方 GitHub 与轨迹展示页面在线可访问；未独立复现实验。

[arXiv:2612.29976v1](https://arxiv.org/html/2612.29976v1) · [Official GitHub](https://github.com/FreedomIntelligence/OSNativeAgent) · [Trajectory Showcase](https://qiming-zhu.github.io/OSNativeAgent-trajectories/)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

DynamicWorld 以**持续演化移动端多任务生命周期管理与主动响应能力**为测量对象，突破传统移动代理“单指令—静止环境—执行完即退出”的回合制范式，检验代理能否在应用状态、设备通知、时间推进与用户计划同步变化的多任务环境中持久跟踪并准确履约。

- **16 场景、88 项并发动态任务与双接口持久化应用**：基准在 Android 17 模拟器中部署 **18 款共享同一持久化数据的双接口应用**（同时暴露传统图形界面 GUI 与 Android `AppFunctions` 结构化接口），编排 **16 个固定时间轴场景**，每个场景并行交织 **4–6 项彼此关联的任务**（全集共 **88 项任务**）。动态性体现在：69/88 项任务在委派之后遭遇环境或需求变更，且 **23 个时间轴事件会同时影响 2–4 项并发任务**，覆盖六大主挑战——适时行动（Timely action，21）、计划调整（Plan adaptation，22）、例行执行（Routine execution，5）、授权执行（Authorized execution，11）、意图澄清（Intent clarification，8）与跨源信息整合（Information integration，21）。评测以 **540 项按时间窗口切分的阶段检查**（其中 459 项发生在初始委派之后）替代单一终态检查。
- **相比既有基准**：相比单任务孤立重置的 [AndroidWorld](androidworld.md)、[AndroidDaily](androiddaily.md) 与 [PhoneBench](phonebench.md)，以及聚焦语音/单次打断的 [DuplexGUI](duplexgui.md)，DynamicWorld 首次把“多任务并发共享状态 + 后台时间轴事件驱动 + GUI 与 OS 原生 AppFunctions 双执行通路”纳入统一可复现评估，并同步核算调用次数、词元成本与向用户求助频次。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

DynamicWorld 在同一 Android 17 模拟器与 3×3 系统-模型矩阵上对比三套代表性移动代理架构，并通过多轮重复运行与组件消融确保架构对比的公平比较与可解释性。

- **3 套架构 × 3 款骨干 × 3 次独立运行**：三套代理系统分别为纯截图对话历史架构 `MobileWorld`（增补定时回顾以适配动态环境）、带持久记忆与技能库并接收截图+UI 树的 `MobileClaw`（增补通知投递），以及基于 DeepSeek Harness 构建、统一观测系统通知并优先调用 `AppFunctions`（无接口时回退 GUI）的 `OS-native`。每套架构分别搭载 `GPT-5.4`、`GPT-5.4-mini` 与 `Gemini 3.5 Flash` 各跑 **3 次独立运行**，交互式用户模拟器固定为 `Gemini 3.5 Flash`；结构化检查由程序确定性判定，开放式检查采用 `GPT-5.6 Terra` 裁判（人工抽检一致率 Cohen’s $\kappa=0.85$）。
- **架构组件消融验证**：表 3 在 `GPT-5.4` 单次运行上对 `OS-native` 执行三项去耦消融——移除主动事件唤醒（`-Proactive`）掉分 **-18.2 pp 至 60.2%**，移除持久化跨任务状态（`-Persistent`）掉分 **-9.1 pp 至 69.3%**，移除高效 AppFunctions 通路（`-Efficient`）掉分 **-6.8 pp 至 71.6%** 且调用次数激增 **+42%**、词元开销暴涨 **+70%**。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表 2：DynamicWorld 全集 88 项并发动态任务（16 个时间轴场景、18 款支持 GUI 与 AppFunctions 的持久化 Android 17 应用、540 项窗口检查；Gemini 3.5 Flash 用户模拟器、结构化状态检查 + GPT-5.6 Terra 裁判），报告 3 次独立运行的总体成功率（%）、三类核心子维度成功率（%）以及每场景平均模型调用次数与词元消耗（M）。

| 模型 / 系统 | Overall SR (%) | Timely Action (%) | Plan Adaptation (%) | Info Integration (%) | Mean Calls | Tokens (M) |
|---|---|---|---|---|---|---|
| OS-native (GPT-5.4) | 78.4 | 88.9 | 83.3 | 61.9 | 142 | 2.5 |
| OS-native (Gemini 3.5 Flash) | 73.9 | 87.3 | 80.3 | 49.2 | 170 | 4.5 |
| MobileClaw (Gemini 3.5 Flash) | 51.9 | 39.7 | 68.2 | 42.9 | 341 | 5.2 |
| MobileClaw (GPT-5.4) | 47.0 | 49.2 | 57.6 | 44.4 | 291 | 3.4 |
| MobileWorld (Gemini 3.5 Flash) | 44.3 | 34.9 | 36.4 | 31.7 | 120 | 2.2 |
| OS-native (GPT-5.4-mini) | 36.7 | 46.0 | 37.9 | 19.0 | 100 | 1.6 |
| MobileWorld (GPT-5.4) | 21.2 | 20.6 | 15.2 | 15.9 | 103 | 1.5 |
| MobileClaw (GPT-5.4-mini) | 17.0 | 20.6 | 22.7 | 11.1 | 197 | 1.7 |
| MobileWorld (GPT-5.4-mini) | 4.5 | 4.8 | 0.0 | 0.0 | 61 | 0.8 |

表 2 量化展示了移动代理从“纯屏幕轮询”演进到“系统原生事件+函数”的代差与残余瓶颈：
- **OS-native 以更低开销大幅领先两类 GUI 架构**：在 `GPT-5.4` 上，`OS-native` 取得全场最高 **78.4%**（±3.0，142 次调用、2.5M 词元），比 `MobileClaw`（**47.0%**，291 次调用、3.4M 词元）高出 **+31.4 pp** 且调用量减半，更领先纯截图 `MobileWorld`（**21.2%**）达 +57.2 pp；在 `Gemini 3.5 Flash` 上同样以 **73.9%**（±1.1，170 次调用）大幅超越 `MobileClaw`（**51.9%**，341 次调用）与 `MobileWorld`（**44.3%**）。
- **及时行动与计划适配分化最剧烈**：在最考验动态监控的 `Timely action`（21 题）与 `Plan adaptation`（22 题）上，`OS-native (GPT-5.4)` 分别达到 **88.9%** 与 **83.3%**，而 `MobileWorld (GPT-5.4)` 仅 **20.6%** 与 **15.2%**，`MobileClaw` 也停留在 39.7%–68.2%；小模型 `GPT-5.4-mini` 在三套架构上分别跌至 36.7%、17.0% 与 4.5%。
- **跨源信息整合仍是共同短板**：即便是全场冠军 `OS-native (GPT-5.4)`，在需要跨多应用与历史记录汇总判断的 `Information integration`（21 题）上仍仅 **61.9%**（`OS-native / Gemini 3.5 Flash` 仅 **49.2%**），且所有架构均未触及 80% 饱和线。

[arXiv:2612.29976v1](https://arxiv.org/html/2612.29976v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

DynamicWorld 成功将移动代理评测推进到并发多任务时间轴范式，但接口特权差异、小规模场景与模拟器重叠仍构成关键边界。

- **边界与混杂**：`OS-native` 受益于 18 款定制应用完整暴露的 Android `AppFunctions` 与系统通知总线，与仅靠屏幕/UI 树的基线属系统级接口对比；而现实第三方生态中绝大多数商业应用尚未开放完整 `AppFunctions`；`Gemini 3.5 Flash` 同时担任用户模拟器与受测模型之一，存在一定同家族偏好风险；16 个场景、88 项任务的总体规模相对紧凑，且全部时间轴按预设脚本推进，不含开放网络突发异常。
- **未覆盖缺口与下一步**：基准尚未评测开源权重骨干（如 Qwen/DeepSeek 视觉模型）、稀疏 `AppFunctions` 覆盖下的降级鲁棒性、隐私越权通知拦截以及真实网络延迟下的并发竞争；下一步控制应在同等工具面下拆分 GUI-only 与混合 AppFunctions 榜单，并引入仅部分开放接口的真实第三方应用与更长周期（跨日/跨周）并发场景。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.29976v1](https://arxiv.org/html/2612.29976v1) · [Official GitHub](https://github.com/FreedomIntelligence/OSNativeAgent) · [Trajectory Showcase](https://qiming-zhu.github.io/OSNativeAgent-trajectories/)
