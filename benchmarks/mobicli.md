# MobiCLI

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-22` · [原始来源](https://arxiv.org/html/2612.37049v1)<br>
> **Kimi K2.6 + MobiMux — GUI+CLI SR (%): 57.4%** (全场最高（24.0 步，SA 99.2%，含冻结经验池）)；**Claude Opus 4.8 — GUI+CLI SR (%): 55.7%** (零样本最高（纯 GUI 仅 7.4%，CLI 68.3% / 混合 42.4%）)；**UI-Venus-1.5 / GUI-Owl-1.5 — GUI+CLI SR (%): 1.6%** (专用手机模型集体失守（MAI-UI-8B 与 GELab-Zero-4B 仅 0.8%）)<br>
> <sub>表 3：MobiCLI 全集 122 项离线 Android 任务（63 项 CLI + 59 项混合，50 步上限，确定性状态校验），GUI+CLI 双通道任务成功率 SR（%）。<em>MobiMux 在同等规模独立训练集上构建经验池后冻结评测，与纯零样本直推模型属系统级对比；离线模拟器提供标准 Shell 权限。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](mobicli.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-gui) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/mobicli.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Computer-Use & GUI Agents · 🔭 前沿 (Frontier) · `2026-12-22` |
| **核心考察** | 面向离线 Android 环境的 GUI+CLI 混合移动代理基准，包含 18 款应用、5 类命令行优势场景共 122 项任务（63 项纯 CLI + 59 项混合），揭示引入终端通道可将前沿通用模型成功率从 7.4% 推升至 55.7%，而现有专用手机 GUI 模型普遍跌至 1.6% 以下。 |
| **评测维度** | `移动端 GUI 操控` · `跨应用工作流` · `环境状态核验` · `长程多步界面规划` · `代码与研究仓库` · `多模态与 GUI` · `多源与异构数据` · `执行成功` · `效率与成本` · `确定性指标` · `可执行验证` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.37049v1) · [💻 代码](https://github.com/jhaozeng/MobiCLI) · [📊 结构化结果 JSON](../data/results/mobicli.json) · [📚 引用 0](https://openalex.org/W7254144222) |
| **相关评测** | [DynamicWorld](dynamicworld.md) · [OS-Omni](os-omni.md) · [PhoneBench](phonebench.md) · [ProSeek-Bench](proseek-bench.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/mobicli-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/mobicli-light.svg" />
  <img alt="MobiCLI 主轨道成绩对比图（GUI+CLI Success Rate (%)）" src="../assets/charts/mobicli-light.svg" width="100%" />
</picture>

<sub>GUI+CLI Success Rate (%) · 18 条已记录结果 · 7 个骨干模型 · 已记录最佳：57.4%（MobiMux (GUI+CLI, frozen experience pool) / Kimi-K2.6） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/mobicli.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部正文（Introduction、Related Work、MobiCLI Benchmark、MobiMux Framework、Experiments、Conclusion）与附录（含 18 款应用与 5 类 CLI 优势场景统计、表 3 主结果、表 4 CLI/混合拆解、按领域与经验池消融），并核验官方 GitHub 仓库在线可访问；未独立复现实验。

[arXiv:2612.37049v1](https://arxiv.org/html/2612.37049v1) · [Official GitHub](https://github.com/jhaozeng/MobiCLI)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

MobiCLI 以**移动端 GUI 与终端命令行（CLI）协同执行能力**为测量对象，专门检验手机代理在面对批量操作、文件治理、精确计算、结构化数据处理与系统级配置任务时，能否超越纯触屏点击范式，主动调用 Android Shell 命令并在必要时与图形界面无缝衔接。

- **122 项离线任务与五类 CLI 优势场景**：测试集在可复现离线 Android 模拟器中部署 **18 款真实开源/系统应用**（覆盖 7 个日常领域），构造 **122 项确定性校验任务**，严格划分为 **63 项纯 CLI 任务**（可通过 Shell 命令与本地应用数据库/文件系统直接完成）与 **59 项 GUI-CLI 混合任务**（需要交替执行触屏操作与终端脚本）。任务覆盖五大天然适合命令行的场景：Batch Operations（批量操作）、File Management（文件管理）、Computational Tasks（计算分析）、Data Processing（数据处理）与 System Operations（系统运维）。环境同时提供 **6 份按需查阅的技能文档**（如数据库路径、ADB/内容提供器规范），避免单纯考查生僻命令记忆。
- **相比既有基准**：相比仅开放纯 GUI 动作空间的 [AndroidWorld](androidworld.md)、[AndroidDaily](androiddaily.md) 与 [PhoneBench](phonebench.md)，以及面向桌面 Linux 评估 Shell/GUI 通道选择的 [ShellOrScreen](shellorscreen.md)，MobiCLI 首次在移动操作系统上建立“同题配对 GUI-only 与 GUI+CLI 双协议”的受控实验框架，并用 Shell 采用率（SA）与 CLI/混合拆分直接揭示当前手机专用模型过度拟合触屏点击分布的结构性短板。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

MobiCLI 在统一离线 Android 模拟器、统一 50 步上限与确定性脚本判分协议下对比通用前沿多模态模型、专用手机 GUI 模型及作者提出的经验复用框架 `MobiMux`，以确保不同通道设置的公平比较。

- **双通道动作空间与确定性验证**：在 `GUI-only` 设置中，代理仅能执行点击、滑动、输入等触屏原语；在 `GUI+CLI` 设置中，额外开放 Android Shell 命令执行接口与 6 份按需技能文档。全部 122 题通过检查应用数据库、文件系统产物与系统状态给出确定性二元通过判定（零 LLM 裁判噪声），并统计全体任务平均步数（`Avg. Steps`）与至少调用一次 Shell 的任务占比（`SA`）。
- **零样本基线与经验池系统的比较边界**：主表 3 涵盖 4 款通用模型（`Claude Opus 4.8`、`Kimi K2.6`、`Seed2.0 Pro`、`Qwen3.5-35B-A3B`）与 4 款开源手机专用模型（`UI-Venus-1.5-30B-A3B`、`GUI-Owl-1.5-32B-Think`、`MAI-UI-8B`、`GELab-Zero-4B`）的零样本评测，同时报告 `MobiMux` 在同等规模独立训练集上提炼并冻结经验池后的增益（`Kimi K2.6 + MobiMux` 与 `Seed2.0 Pro + MobiMux`）；后者属含离线任务经验蒸馏的系统级对比，不可与零样本直推混为一谈。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表 3：MobiCLI 全部 122 项离线 Android 任务（63 项纯 CLI + 59 项 GUI-CLI 混合，覆盖 18 款应用、5 类 CLI 优势场景、6 份按需技能文档、50 步上限与确定性状态/输出检验），对比 8 款基座模型在 GUI-only 与 GUI+CLI 两种设置及 2 套 MobiMux 系统的成功率 SR（%）、GUI+CLI 平均步数与 Shell 采用率 SA（%）。

| 模型 / 系统 | GUI-only SR (%) | GUI+CLI SR (%) | GUI+CLI Avg Steps | Shell Adoption (%) |
|---|---|---|---|---|
| Kimi K2.6 + MobiMux | – | 57.4 | 24.0 | 99.2 |
| Claude Opus 4.8 | 7.4 | 55.7 | 16.7 | 100.0 |
| Kimi K2.6 | 7.4 | 43.4 | 18.5 | 99.2 |
| Seed2.0 Pro + MobiMux | – | 42.6 | 35.2 | 88.5 |
| Seed2.0 Pro | 11.5 | 26.2 | 24.3 | 84.4 |
| Qwen3.5-35B-A3B | 2.5 | 13.9 | 27.7 | 75.4 |
| UI-Venus-1.5-30B-A3B | 1.6 | 1.6 | 45.1 | 0.0 |
| GUI-Owl-1.5-32B-Think | 1.6 | 1.6 | 41.2 | 39.3 |
| MAI-UI-8B | 2.5 | 0.8 | 45.9 | 13.9 |
| GELab-Zero-4B | 0.8 | 0.8 | 40.4 | 0.0 |

表 3 与表 4 揭示出三项高度一致的量化证据：
- **Shell 通道释放巨幅上限并压缩步数**：纯 GUI 条件下所有 8 款基座模型均被锁死在 **11.5% 以下**（`Claude Opus 4.8` 与 `Kimi K2.6` 仅 **7.4%**），开放 CLI 后 `Claude Opus 4.8` 跃升 **+48.3 pp 至 55.7%**（步数从 32.7 锐减至 **16.7**，SA 100.0%），`Kimi K2.6` 升至 **43.4%**（+36.0 pp，步数从 35.3 降至 18.5），`Seed2.0 Pro` 升至 **26.2%**。
- **专用手机 GUI 模型在混合范式下集体失效**：全部 4 款手机专用模型在 `GUI+CLI` 下仅获 **0.8%–1.6%**（`UI-Venus-1.5-30B-A3B` 与 `GELab-Zero-4B` 的 Shell 采用率甚至为 **0.0%**，`MAI-UI-8B` 开放 CLI 后反从 2.5% 降至 0.8%），暴露出纯 GUI 轨迹微调导致的工具泛化塌陷。
- **混合编排仍是主要瓶颈**：表 4 拆分显示即便是零样本最强的 `Claude Opus 4.8`，在纯 CLI 任务上可达 **68.3%**（7.4 步），但在需要界面与命令行交替协同的 Hybrid 任务上跌至 **42.4%**（22.4 步），`Qwen3.5-35B-A3B` 混合任务更降至 **0.0%**；叠加 `MobiMux` 后 `Kimi K2.6` 升至 **57.4%**、`Seed2.0 Pro` 升至 **42.6%**，但同时平均步数也分别增加至 24.0 步与 35.2 步。

[arXiv:2612.37049v1](https://arxiv.org/html/2612.37049v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

MobiCLI 清晰证明了移动端引入 CLI 通道的必要性与现有专用手机模型的泛化局限，但模拟器权限假设与经验池混杂界定了其结论边界。

- **边界与混杂**：离线 Android 模拟器默认提供畅通的 Shell/文件系统访问权限，与现实中未 Root 消费级 Android/iOS 手机的沙盒权限限制存在明显落差；`MobiMux` 的 57.4% 与 42.6% 依赖在同分布独立训练集上蒸馏的经验库，不可直接视作零样本模型能力；测试规模 122 题偏紧凑，且 6 份人工编写的技能文档本身承担了部分环境发现工作。
- **未覆盖缺口与下一步**：基准尚未覆盖在线云同步应用、受限非 Root 权限（如受控 AppFunctions/Intents 边界）、CLI 误操作安全防护（如删除数据或越权读写）以及端侧推理时延与电量消耗；下一步控制应将零样本与经验复用严格分轨，并引入权限沙盒与风险操作保护条件，检验代理在安全约束下的混合移动自动化能力。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.37049v1](https://arxiv.org/html/2612.37049v1) · [Official GitHub](https://github.com/jhaozeng/MobiCLI)
