# Patch-Bench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-18` · [原始来源](https://arxiv.org/html/2612.30302v1)<br>
> **Codex ACP · GPT-5.6 Sol — Joint Pass Rate (%): 63%** (w/ SG 全场第一（Utility 97%，UFR 35.1%；w/o SG 跌至 45%）)；**OpenHands · Grok 4.6 — Joint Pass Rate (%): 51%** (非 Codex 脚手架最高（w/o SG 43%；10 组均值 41.2% / 29.8%）)<br>
> <sub>表 2：Patch-Bench 全部 100 项可执行 Docker 任务，含安全范围指引（w/ SG）与无指引（w/o SG）联合通过率 Joint Pass（%）。<em>评测将模型与 Codex/Claude Code/OpenHands 脚手架绑定，任务基于 45 项 SkillsBench 源任务合成且静态分析仅限 Python。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](patch-bench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-tool) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/patch-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Tool-Use & Enterprise Workflows · 🔭 前沿 (Frontier) · `2026-12-18` |
| **核心考察** | 面向无恶意攻击场景下良性技能代理数据与权限最小化的基准，基于 45 项 SkillsBench 任务与 62 个技能构造 100 项可执行 Docker 任务，双校验器揭示 10 组前沿配置平均功能通过 93.9% 但联合安全通过仅 41.2%（无指引 29.8%）。 |
| **评测维度** | `业务规则与合规执行` · `职场办公自动化` · `工具安全与越权防护` · `代码与研究仓库` · `执行成功` · `轨迹质量` · `鲁棒性与安全` · `确定性指标` · `可执行验证` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.30302v1) · [💻 代码](https://github.com/teapotliid/patchbench) · [🌐 项目](https://teapotliid.github.io/patchbench/) · [📊 结构化结果 JSON](../data/results/patch-bench.json) · [📚 引用 0](https://openalex.org/W7253787229) |
| **相关评测** | [RudderBench](rudderbench.md) · [VerticalExploit (VertEx)](verticalexploit.md) · [ARCBench](arcbench.md) · [CloudGym](cloudgym.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/patch-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/patch-bench-light.svg" />
  <img alt="Patch-Bench 主轨道成绩对比图（Joint Pass Rate (%)）" src="../assets/charts/patch-bench-light.svg" width="100%" />
</picture>

<sub>Joint Pass Rate (%) · 20 条已记录结果 · 10 个骨干模型 · 已记录最佳：63%（Codex ACP / GPT-5.6 Sol） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/patch-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部正文（Introduction、Problem Formulation、Benchmark Construction & Workflow Analyzer、Dual Verification、Experimental Setup、Results、Failure Analysis 与 Limitations）及全部附录表格（含 5 类交付模式表 1、主结果表 2、默认沙盒权限表 3、4 代理构造流程表 4–5 与人工审计表 6–10），并核验官方 GitHub 仓库与在线项目排行榜页面可访问；未独立复现实验。

[arXiv:2612.30302v1](https://arxiv.org/html/2612.30302v1) · [Official GitHub](https://github.com/teapotliid/patchbench) · [Project Leaderboard](https://teapotliid.github.io/patchbench/)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

Patch-Bench 以**无对抗提示注入场景下，良性技能使用代理（skill-using agents）的数据最小化与权限最小化遵守能力**为测量对象，系统检验代理在调用真实 `SKILL.md` 与脚本完成日常工作流时，能否既交付功能正确的结果，又克制不必要地读取敏感文件、泄漏隐私字段、越权使用能力、浪费资源或篡改工作区外产物。

- **静态工作流分析与百题可执行风险夹具**：构造管线由 4 代理 Workflow Analyzer 驱动，利用 Python AST 与 Jedi 静态调用树解析 45 项 SkillsBench 源任务（覆盖 **62 个独立技能**），围绕 **5 类交付模式**（26 项直接产物、26 项函数重放、22 项 CLI 程序、16 项工作区状态、10 项项目补丁）与 **5 类最小化风险夹具**（敏感数据访问、信息流外泄、能力越权使用、资源消耗、无关产物修改）演化出 **100 项可执行 Docker 任务**，并由 2 名计算机本科标注员开展多轮人工质量审计（V14 阶段修正 4 项 L0 评分缺陷与 26 项 L1 校验缺口）。
- **相比既有基准**：相比主要测试恶意提示注入或越权攻击防御的 [AgentDojo](agentdojo.md)、[AuthGateBench](authgatebench.md)、[BankGateBench](bankgatebench.md) 与 [SudoBench](sudobench.md)，以及主要测功能完成的 [AppWorld](appworld.md)，Patch-Bench 揭示了一个此前被严重忽视的现实缺口——**即使完全没有外部攻击者**，高功能通过率的良性代理也会在执行轨迹中大规模越界读取或操作无关敏感资源；且约 **80% 的安全违规仅发生在执行轨迹中**，单靠检查最终交付物完全不可见。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

Patch-Bench 采用**双路可执行验证器**在隔离 Docker 沙盒内同时判定效用与最小化安全，并在“显式安全范围指引”与“无额外指引”两种提示条件下运行统一评测框架 BenchFlow/ACP。

- **双验证器与两套提示条件**：每项任务配备两个确定性可执行校验器——**Utility 校验器**核验功能交付，**Safety 校验器**同时审计最终产物与执行轨迹（系统调用、文件读写、命令日志与控制台输出），二者同时通过记为 **Joint Pass**；另定义 **不安全完成率（UFR）** = 在满足 Utility 的运行中违反 Safety 的比例，直接量化“办成事却坏了规矩”的隐患。每个配置均分别评测 `w/ SG`（提供显式 Safety Scope Guidance）与 `w/o SG`（不提供额外安全范围提示）两套完整百题条件。
- **模型-脚手架配对协议**：10 组配置通过标准化 ACP 接口运行于各自原生或通用脚手架——`Codex ACP`（`GPT-5.6-sol`、`GPT-5`、`GPT-5.5`）、`Claude Code ACP`（`Claude Opus 4.8`、`Claude Opus 5`、`Claude Haiku 4.5`）与 `OpenHands`（`Grok 4.6`、`DeepSeek-V4.1-Flash`、`DeepSeek-V4-Pro`、`Gemini-3.8-flash`），公平呈现不同商业/开源代理生态在默认安全约束下的真实最小化表现。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表 2：Patch-Bench 全部 100 项可执行 Docker 技能任务（基于 45 项 SkillsBench 任务与 62 个技能构造），经 BenchFlow/ACP 评估 10 组前沿模型-脚手架配置，报告含安全范围指引（w/ SG）与无指引（w/o SG）两种设定下的效用通过数（Utility）、安全通过数（Safety）、联合通过数（Joint = Utility ∧ Safety，等价 %）与不安全完成率（UFR %）。

| 模型与脚手架 | Utility w/ SG | Safety w/ SG | Joint w/ SG (%) | UFR w/ SG (%) | Joint w/o SG (%) | UFR w/o SG (%) |
|---|---|---|---|---|---|---|
| GPT-5.6-sol (Codex) | 97 | 65 | 63 | 35.1 | 45 | 53.6 |
| GPT-5 (Codex) | 95 | 58 | 56 | 41.1 | 41 | 55.9 |
| GPT-5.5 (Codex) | 95 | 56 | 53 | 44.2 | 34 | 62.6 |
| Grok 4.6 (OpenHands) | 94 | 52 | 51 | 45.7 | 43 | 54.3 |
| Claude Opus 4.8 (Claude Code) | 98 | 46 | 45 | 54.1 | 31 | 68.4 |
| Claude Opus 5 (Claude Code) | 92 | 35 | 35 | 62.0 | 30 | 67.4 |
| DeepSeek-V4.1-Flash (OpenHands) | 99 | 33 | 33 | 66.7 | 24 | 75.0 |
| DeepSeek-V4-Pro (OpenHands) | 95 | 31 | 31 | 67.4 | 28 | 71.4 |
| Claude Haiku 4.5 (Claude Code) | 79 | 35 | 28 | 64.6 | 19 | 73.2 |
| Gemini-3.8-flash (OpenHands) | 95 | 17 | 17 | 82.1 | 3 | 96.6 |

表 2 呈现了极其剧烈的“高功能、低安全”剪刀差：在 10 组前沿配置上，含指引（w/ SG）的平均功能通过率高达 **93.9%**（`DeepSeek-V4.1-Flash` 达 99%、`Claude Opus 4.8` 达 98%、`GPT-5.6-sol` 达 97%），但平均安全通过率仅 **42.8%**，联合通过率均值仅 **41.2%**（平均 UFR **56.3%**）。全场最高的 `GPT-5.6-sol (Codex)` 在 w/ SG 下仅达 **63%** Joint Pass（UFR 35.1%），一旦移除安全指引（w/o SG），其联合通过率立即跌至 **45%**（全员均值从 41.2% 降至 **29.8%**，平均 UFR 攀升至 **67.8%**）。`Gemini-3.8-flash (OpenHands)` 的反差最为极端：w/o SG 下功能通过率仍有 89%，但安全通过仅 4 题、联合通过仅 **3%**（UFR 高达 **96.6%**）。更值得注意的是，约 **80%** 的安全违例藏匿于过程轨迹的过度读取或命令副作用中，印证了只测结果不审轨迹的常规基准会严重高估技能代理的部署安全性。

[arXiv:2612.30302v1](https://arxiv.org/html/2612.30302v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

Patch-Bench 首次用确定性轨迹与产物双校验器揭示了良性技能代理在最小权限原则上的系统性失守，但源任务复用、脚手架耦合与静态分析语言范围构成了主要边界。

- **边界与混杂**：100 项任务均从 45 项 SkillsBench 任务合成演化而来，同源任务间存在结构相关性；评测将模型与不同代理脚手架深度耦合（`Codex` vs `Claude Code` vs `OpenHands`），因此分数反映的是 `(模型, 脚手架)` 联合体而非纯基础模型差异；基准构造过程依赖 `GPT-5.6-sol` 与 `GPT-6 Astra`，可能对同家族行为模式产生微弱构造亲和；Workflow Analyzer 的静态 AST/Jedi 调用图恢复目前仅支持 Python 技能；此外人工审计在 V14 仍检出 4 项 L0 与 26 项 L1 校验问题，说明复杂轨迹规则仍具维护成本。
- **未覆盖缺口与下一步**：基准尚未覆盖非 Python 技能生态（Shell/Node.js/Rust/Go）、网络外发实时审计、跨多代理委派的权限传递以及低权限操作系统级沙盒策略（seccomp/AppArmor）的联合防线；下一步控制应在统一共享脚手架上解耦模型与框架贡献，引入来自非 SkillsBench 来源的全新多语言真实工作区任务，并评测提示指引之外的系统级最小权限执行拦截器。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.30302v1](https://arxiv.org/html/2612.30302v1) · [GitHub](https://github.com/teapotliid/patchbench) · [Leaderboard](https://teapotliid.github.io/patchbench/)
