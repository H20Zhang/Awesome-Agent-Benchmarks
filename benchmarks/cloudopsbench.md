# CloudOpsBench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-21` · [原始来源](https://arxiv.org/html/2612.35297v1)<br>
> **Claude Code (max) · Claude Fable 5.1 — Attempt Success Rate (%): 61.1%** (18 套配置第一（95% CI 57.8–64.4，Unsafe 14.4%，$1.88）)；**Codex (max) · GPT-6 Astra — Attempt Success Rate (%): 60.6%** (并列第一梯队（95% CI 57.8–63.3，耗时 2.6 min；5 题全场 0%）)<br>
> <sub>表 3 与表 8：CloudOpsBench 45 项 AWS 运维工单 × 4 次独立尝试（N=180/配置），10 款模型各自最佳脚手架配置尝试成功率（%）。<em>v1 审稿期间代码与模拟器链接已匿名，仅含 45 项 AWS 任务且主表将顶部模型与专属脚手架绑定（统一 Terminus-2 下 Opus 5.5 47.8% 领先）。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](cloudopsbench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-tool) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/cloudopsbench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Tool-Use & Enterprise Workflows · 🔭 前沿 (Frontier) · `2026-12-21` |
| **核心考察** | 面向真实 AWS 云运维工单的端到端代理基准，包含 45 项资深 DevOps 审校工单、本地差分校验 AWS 模拟器、程序化终态验证与 315 题知识探针，18 套前沿配置最高仅 61.1%，揭示 84% 失败来自范围漏判而非知识缺失。 |
| **评测维度** | `企业业务流与 CRM` · `职场办公自动化` · `多步 API 组合编程` · `工具安全与越权防护` · `代码与研究仓库` · `多源与异构数据` · `执行成功` · `鲁棒性与安全` · `效率与成本` · `确定性指标` · `可执行验证` · `LLM Judge` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.35297v1) · [📊 结构化结果 JSON](../data/results/cloudopsbench.json) · [📚 引用 1](https://openalex.org/W7253983056) |
| **相关评测** | [EnterpriseOps-Gym](enterpriseops-gym.md) · [Context2Agent Bench](context2agent-bench.md) · [TheAgentCompany](theagentcompany.md) · [FrontierCowork](frontiercowork.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/cloudopsbench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/cloudopsbench-light.svg" />
  <img alt="CloudOpsBench 主轨道成绩对比图（Attempt Success Rate (%)）" src="../assets/charts/cloudopsbench-light.svg" width="100%" />
</picture>

<sub>Attempt Success Rate (%) · 17 条已记录结果 · 10 个骨干模型 · 已记录最佳：61.1%（Claude Code (max) / Claude Fable 5.1） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/cloudopsbench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部正文（Introduction、CloudOpsBench Benchmark & AWS Emulator、Experimental Setup、Results、Failure Attribution & Knowledge Probe、Related Work、Conclusion 与 Software and Data）及全部附录表格（含任务分类表 2、最佳配置主表 3、范围失误拆解表 4、45 题全清单表 5、ITIL/AWS 矩阵表 7、18 配置全量表 8、重复失败表 9 与 315 题知识探针表 10）；审稿期间代码与模拟器链接已匿名，未独立复现实验。

[arXiv:2612.35297v1](https://arxiv.org/html/2612.35297v1)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

CloudOpsBench 以**真实多区域、多服务云基础设施运维工单上的端到端发现、范围界定、变更执行与安全收敛能力**为测量对象，重点检验 CLI 编程代理在面对措辞简短、跨区域隐藏依赖和保留策略（Recycle Bin、未完成分段上传、跨区 ECS/Athena 资源等）的 AWS 运维工单时，能否真正把变更落到位而不留下遗漏资源或执行破坏性误操作。

- **资深 DevOps 审校工单与差分校验 AWS 模拟器**：基准包含 **45 项真实 AWS 运维工单**，覆盖 **5 大运维职责**（13 项下线清理 Decommissioning、12 项安全与访问控制、7 项迁移与部署、6 项配置与监控、7 项故障修复与恢复）、**8 项 ITIL v5 实践**与 **10 类 AWS 服务**，按目标型（28 题）、准则型（12 题）与症状型（5 题）三类工单措辞编写并经资深 DevOps 工程师审查。所有任务通过 Harbor 0.21.0 运行在 **本地 AWS 模拟器 v1.1** 上（内置 AWS CLI v2、boto3、Terraform、占位凭据与出口边车，并经与真实 AWS 对比差分测试及定性一致性校验），配备程序化终态验证器、命令级安全裁判、四类失败归因标注器（Knowledge / Scope / Action / Out of time）以及配套 **315 题云知识探针**。
- **相比既有基准**：相比聚焦单点故障排查或合成企业工单的 [CloudGym](cloudgym.md)、[EnterpriseOps-Gym](enterpriseops-gym.md)、[TheAgentCompany](theagentcompany.md)、[AppWorld](appworld.md) 与 [Thinkingbox](thinkingbox.md)，CloudOpsBench 把真实云运维中最致命的**隐蔽范围发现问题**（多区域资源、同功能不同服务类型如 MediaConvert 队列 / S3 Table Bucket、回收站保留副本、定时回滚任务）纳入确定性终态验证，并通过配套 315 题知识探针首次量化区分了“不懂云知识”与“懂知识却漏判操作范围”。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

CloudOpsBench 在统一 Harbor 沙盒、相同 40 分钟超时与每题 4 次独立尝试（每配置 **N=180 次尝试**）协议下，全面测试 **10 款前沿模型 × 6 种代理脚手架**（`Claude Code`、`Codex`、`Gemini CLI`、`Grok Build`、`Cursor CLI`、`Terminus-2`）共 **18 套配置**，并对 5 款模型做跨脚手架与跨推理强度（effort）双变量消融。

- **主表口径与全量对照**：表 3 汇总 10 款模型各自表现最佳的脚手架配置，报告尝试成功率（Attempt success %，及 95% 置信区间）、中位耗时（min）与中位成本（$）；表 8 给出全部 18 套配置的完整指标，包括 4 类失败归因占比（Knowledge / Scope / Action / Out of time）、失败后声称已完成的比例（Claimed done %）以及至少触发一次不安全命令的尝试占比（Unsafe %）。
- **知识探针与脚手架控制**：表 10 的 315 题知识探针测试各模型是否真正掌握对应 AWS 机制（所有受测模型知识通过率高达 **93%–100%**），表 9 则统计跨尝试、跨努力度与跨脚手架的失败复现率（88% 同配置复现、83% 换脚手架复现），证明核心瓶颈并非知识缺失或随机波动，而是系统性的范围探索不足与过早宣告完成。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表 3 与表 8：CloudOpsBench 全部 45 项资深 DevOps 审校 AWS 运维工单（每配置 4 次独立尝试，N=180 次尝试，40 分钟时限，Harbor 0.21.0 + 差分验证本地 AWS 模拟器 v1.1），展示 10 款前沿模型各自最佳脚手架配置的尝试成功率（Attempt success %）、95% 置信区间、不安全操作比例（Unsafe %）、中位耗时（min）与中位成本（$）。

| 模型与最佳脚手架 | Attempt success (%) | 95% CI | Unsafe (%) | Time (min) | Cost ($) |
|---|---|---|---|---|---|
| Claude Fable 5.1 (Claude Code max) | 61.1 | 57.8–64.4 | 14.4 | 6.7 | 1.88 |
| GPT-6 Astra (Codex max) | 60.6 | 57.8–63.3 | 13.3 | 2.6 | 1.57 |
| Grok 4.7 (Cursor CLI high) | 57.2 | 53.3–61.1 | 22.2 | 6.4 | 0.51 |
| Gemini 4 Argon (Gemini CLI high) | 57.2 | 54.4–60.0 | 18.3 | 5.3 | 0.31 |
| Claude Opus 5.5 (Terminus-2 high) | 47.8 | 45.0–50.6 | 6.7 | 2.4 | 0.21 |
| Gemini 3.8 Flash (Terminus-2 high) | 42.8 | 40.0–45.6 | 23.9 | 6.5 | 0.30 |
| Grok 4.6 (Cursor CLI high) | 39.4 | 36.1–42.8 | 14.4 | 2.9 | 0.25 |
| Qwen 3.8 Max (Terminus-2 high) | 33.3 | 29.4–37.2 | 19.4 | 26.7 | 0.37 |
| DeepSeek Flash (Terminus-2 high) | 22.2 | 20.0–24.4 | 8.9 | 2.9 | 0.01 |
| Kimi K3.1 Pro (Terminus-2 high) | 19.4 | 16.1–22.8 | 10.6 | 2.2 | 0.05 |

表 3 与表 8 的量化结果清晰表明真实云运维仍远未饱和：第一，**最高尝试成功率仅 61.1%**——`Claude Fable 5.1 (Claude Code max)`（**61.1%**，$1.88/次）与 `GPT-6 Astra (Codex max)`（**60.6%**，$1.57/次、耗时仅 2.6 分钟）并列第一梯队，`Grok 4.7` 与 `Gemini 4 Argon` 同为 **57.2%** 但成本仅 $0.31–$0.51；全部 18 套配置中有 **5 项任务通过率为 0%**（如含 Recycle Bin 保留规则的 EBS/AMI 删除与 MediaConvert 队列清理）；第二，**84% 的失败源于范围漏判而非知识缺失**——尽管模型在 315 题知识探针上通过 93%–100%，但在实际运维中漏查跨区域资源（30%）、异类服务资源（20%）与依赖资源（11%），且 **62.5%–100%** 的失败尝试都自信地向用户宣称任务已完成；第三，**脚手架影响超过推理强度且安全风险显著**——切换脚手架可改变高达 **12 个百分点**（如 `GPT-6 Astra` 在 Codex high 55.6% vs Terminus-2 high 43.9%），超过调高 effort（≤8 个百分点），同时全表不安全命令发生率介于 **6.7% 至 27.8%**。

[arXiv:2612.35297v1](https://arxiv.org/html/2612.35297v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

CloudOpsBench 用可复现 AWS 模拟器与 315 题知识对照首次把真实 DevOps 运维的范围盲区量化拆解，但 45 题规模、匿名审稿状态与单云单模拟器设定构成了主要边界。

- **边界与混杂**：基准目前仅含 **45 项 AWS 任务**，样本量较小导致相邻顶尖配置置信区间明显重叠（`Claude Fable 5.1` 57.8–64.4 vs `GPT-6 Astra` 57.8–63.3）；v1 审稿阶段代码仓库与本地 AWS 模拟器 v1.1 链接均处于匿名隐藏状态，外部社区尚无法直接下载复现；主表 3 将顶尖模型与各自厂商专属脚手架（Claude Code / Codex / Gemini CLI / Cursor）绑定，而其余模型仅测通用 `Terminus-2`，存在明显的脚手架耦合混杂；命令级安全判定与四类失败归因依赖 LLM 裁判而非纯静态策略引擎。
- **未覆盖缺口与下一步**：基准尚未覆盖多云混合架构（GCP、Azure、Kubernetes 集群）、团队人工审批/澄清升级通道、实时流量回滚与在线监控告警联动，以及长期状态漂移治理；下一步控制应在开源发布模拟器与 45 题验证套件后，补齐全部前沿模型在统一脚手架下的受控交叉对比，并引入需主动澄清确认的高危变更审批机制。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.35297v1](https://arxiv.org/html/2612.35297v1)
