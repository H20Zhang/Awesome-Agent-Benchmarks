# AutoCV-Bench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-17` · [原始来源](https://arxiv.org/html/2612.29408v1)<br>
> **Independent CV Agent · Claude Fable 5.2 — Unified Mean Score s100 (0–100): 72.1** (单模型最高（超人类 67.4，$22.78/run；Gemini 4 Neon 71.2）)；**CV Expert · Gemini 4 Neon + Sonnet 5.5 — Unified Mean Score s100 (0–100): 72.8** (双模型规划-编码委派最高（$8.57/run，超时率由 48% 降至 11%）)<br>
> <sub>表1：AutoCV-Bench 全集 46 项视觉工程任务，单模型 Independent CV Agent（OpenHands）统一 0–100 均分 s100。<em>仅测 4 款闭源模型且 CV Expert 固定复用 Claude Sonnet 5.5 编码器；所有任务均源于公开视觉数据集。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](autocv-bench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-data) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/autocv-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Data Agents · 🔭 前沿 (Frontier) · `2026-12-17` |
| **核心考察** | 应用级自主计算机视觉工程基准，涵盖 6 大真实行业域、77 份公开数据集与 5 类建模范式的 46 项视觉工程难题（人类专家参考 67.4），并排评测独立 CV 智能体与 CV 专家委派编码架构（最高分 72.1 / 72.8，成本降 59%）。 |
| **评测维度** | `数据代码生成` · `端到端分析` · `ML Engineering` · `代码与研究仓库` · `多源与异构数据` · `回答质量` · `执行成功` · `效率与成本` · `确定性指标` · `可执行验证` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.29408v1) · [💻 代码](https://github.com/mbzuai-oryx/autocv-bench) · [🌐 项目](https://mbzuai-oryx.github.io/autocv-bench) · [📊 结构化结果 JSON](../data/results/autocv-bench.json) · [📚 引用 0](https://openalex.org/W7252902043) |
| **相关评测** | [RSI-Compass](rsi-compass.md) · [DeltaScience](deltascience.md) · [RecurSciBench](recurscibench.md) · [RSI-Exam 1.0](rsi-exam.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/autocv-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/autocv-bench-light.svg" />
  <img alt="AutoCV-Bench 主轨道成绩对比图（Unified Mean Score s100 (0–100)）" src="../assets/charts/autocv-bench-light.svg" width="100%" />
</picture>

<sub>Unified Mean Score s100 (0–100) · 9 条已记录结果 · 5 个骨干模型 · 已记录最佳：72.1（Independent CV Agent · (OpenHands) / Claude Fable 5.2） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/autocv-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 原始材料阅读与来源核验

- **阅读状态**：已阅读原文全部正文及附录（含 46 题 5 范式主性能表 1、成本与超时汇总表、领域/建模范式拆解、失败模式分析与局限讨论），并核验项目主页与 GitHub 仓库在线可访问；未独立复现实验。
- **核验来源**：
- [arXiv:2612.29408v1](https://arxiv.org/html/2612.29408v1) — `https://arxiv.org/html/2612.29408v1`
- [Project page](https://mbzuai-oryx.github.io/autocv-bench) — `https://mbzuai-oryx.github.io/autocv-bench`
- [Official GitHub](https://github.com/mbzuai-oryx/autocv-bench) — `https://github.com/mbzuai-oryx/autocv-bench`
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与方法创新

AutoCV-Bench 的核心**测量对象**是自主智能体端到端解决**应用级真实计算机视觉工程问题**的能力，覆盖从探索数据、选择与组合模型、设计特征与后处理、处理隐式分布偏移到 GPU 训练迭代的完整工程闭环。**相比**此前偏重 Kaggle 表格竞赛或通用 ML 复现的基准（MLE-bench、MLAgentBench、BuggyMLE），AutoCV-Bench 专门面向视觉工程的异构现实，整合 77 份公开数据集构造 46 项跨 6 大行业域的任务，并按实际工程建模范式划分为五类：单模型适配标准验证（SMA-Std，7 题）、单模型适配隐式分布偏移（SMA-Shift，8 题）、定制模型或表征设计（CMD，12 题）、免训练多模型流水线（MMP-Free，7 题）以及可训练多模型流水线（MMP-Train，12 题）。

每项任务保留行业原生评价指标（AP、FROC、Macro-F1、CER、PSNR、IoU、MAE、AUPRO、IDF1、HOTA、xView2、PQ 等），再通过锚定归一化映射到统一 0–100 标度 `s100`，并与同等资源预算下的人类视觉专家基线（均分 `67.4`）及通用编程代理基线（`50.7`）直接对照。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 评测协议与公平比较控制

在**评测协议**上，全部 46 题按任务计算复杂度分配分级 GPU 与墙钟时长预算（R1/R2/R3），智能体在隔离沙箱内自主编写代码、下载/调用预训练视觉骨干并提交最终预测结果，由隐藏测试集确定性打分。

为实现跨架构的**公平比较**，作者在完全相同的 46 题与硬件预算上并行评测两种系统范式：(1) **Independent CV Agent**（单模型自主在 OpenHands 中完成规划与全部编码执行）；(2) **CV Expert**（由前沿模型仅担任高层视觉方案规划与诊断专家，把底层实现委派给固定的 `Claude Code + Claude Sonnet 5.5` 编码执行器，而独立运行的 `Claude Code + Claude Sonnet 5.5` 基线本身仅得 `50.7`）。这种配对设计清晰量化了高层视觉建模决策相对纯代码实现能力的边际贡献以及推理成本/超时率权衡。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 定量证据与核心结果

- **证据来源**：https://arxiv.org/html/2612.29408v1（Table 1）
- **实验条件**：表1：AutoCV-Bench 全集 46 项应用级计算机视觉工程任务（6 大行业域、77 份公开数据集、5 类建模范式 SMA-Std/SMA-Shift/CMD/MMP-Free/MMP-Train，分级 GPU/时间预算），报告单模型 Independent CV Agent（OpenHands）与双模型 CV Expert（委派固定 Claude Code + Claude Sonnet 5.5）的统一 0–100 均分 s100、单次平均成本（美元）与超时率（人类专家参考 67.4，独立编程代理基线 50.7）。

| 系统 / 模型 | Agent s100 | Expert s100 | Agent Cost ($) | Expert Cost ($) | Agent Timeout (%) | Expert Timeout (%) |
|---|---:|---:|---:|---:|---:|---:|
| Claude Fable 5.2 | 72.1 | 70.2 | 22.78 | 6.33 | 0% | 0% |
| Gemini 4 Neon | 71.2 | 72.8 | 11.22 | 8.57 | 48% | 11% |
| GPT-6 Astra | 68.5 | 68.5 | 22.61 | 7.65 | 2% | 0% |
| Muse Wonder Full | 64.0 | 66.5 | 8.16 | 3.81 | 2% | 0% |

- **前沿智能体整体超越人类专家均值，但分布偏移仍是硬伤**：独立代理模式下，`Claude Fable 5.2`（`72.1`）、`Gemini 4 Neon`（`71.2`）与 `GPT-6 Astra`（`68.5`）均超过人类专家参考 `67.4`（显著高于独立编程代理 `50.7`）；但拆解五类范式可见，在 **SMA-Shift（隐式分布偏移）**如停车位占用检测（人类 `81.1` AP，全部代理仅 `8.75–36.7` AP）与 X 光铸件缺陷检测上，自主代理仍远落后人类。
- **CV Expert 规划委派将成本削减 59% 并大幅降低超时**：四种模型平均单次成本由 `$16.19` 降至 `$6.59`（`-59%`），同时均分由 `68.9` 微升至 `69.5`；其中 `Gemini 4 Neon` 从独立运行 `71.2`（`48%` 超时）跃升至 `72.8`（超时降至 `11%`，成本 `$8.57`），`Claude Fable 5.2` 成本由 `$22.78` 骤降 `72%` 至 `$6.33`（`70.2`）。
- **多模型与自定义视觉任务优势突出**：在 6D 物体姿态估计（人类 `27.6` vs. 代理 `79.0–82.2`）与 PCB 缺陷检测（人类 `77.2` vs. 代理 `89.1–97.1`）等需要系统调优与组合预训练视觉模型的任务上，前沿代理大幅领先人类参考。
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 结论边界、混杂因素与未覆盖缺口

当前结果的**结论边界**与主要**混杂**因素需明确标注：**第一**，仅评测 4 款闭源前沿模型，尚未覆盖开源权重模型（如 DeepSeek、Qwen、GLM、Kimi）及 GPT-6.2/6.3 系列，结论代表性受**限制**；**第二**，CV Expert 轨道固定共享 `Claude Sonnet 5.5` 作为底层编码器，因此 `72.8` 高分反映的是双模型协作效能而非单一规划模型的独立工程能力；**第三**，46 项任务构建自 77 份既有公开数据集，尽管验证集划分做了隔离，仍难完全排除模型对知名公开视觉数据集套路的参数先验记忆；**第四**，单次运行评测与 `Gemini 4 Neon` 在独立模式下高达 `48%` 的超时率说明长程训练调度与超时截断对最终均分存在显著扰动。

**未覆盖**的评估**缺口**与**下一步**对照建议：在 Independent CV Agent 主轨补测主流开源与最新旗舰模型，在 CV Expert 轨道做编码器替换消融（如 Sonnet vs. Codex vs. 开源编码器）以解耦规划与实现贡献，并增设截断期后新采集的私有视觉分布偏移测试集。
<!-- EVIDENCE:limitations:END -->
