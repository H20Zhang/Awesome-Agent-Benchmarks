# Codar-Bio-Bench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-16` · [原始来源](https://arxiv.org/html/2612.25928v1)<br>
> **Codar · GPT-6.3-Astra (Medium) — Score_20 (0–100): 91.76** (7 款模型最高（严格通过 17/20，L3 11/20，0.701M tok，9.65 min）)；**Codar · Kimi-K3.1-Pro (High) — Score_20 (0–100): 82.45** (第二名（严格通过 15/20；固定 DeepSeek 框架对比 Codar 79.32 > Codex 76.97）)<br>
> <sub>表7：Codar-Bio-Bench 20 项开放式生信研究（统一 Codar 框架，gpt-6.1-sol 四信号多模态评分），Score_20（0–100）。<em>仅 20 题且使用单一 gpt-6.1-sol 裁判（存在同家族评测偏置风险）；表 4 后 5 套代理源自早期批次。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](codar-bio-bench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-data) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/codar-bio-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Data Agents · 🔭 前沿 (Frontier) · `2026-12-16` |
| **核心考察** | 开放式生物信息学研究基准，涵盖 6 大组学领域的 20 项真实公开数据研究（0.39 MB–16.4 GB，11 中 / 9 英），采用四信号多模态证据评分（347 项研究准则 + 62 个图表源表核验单元 + 误差封顶 + L0–L3 证据分级 + 日志原句轨迹审计）。 |
| **评测维度** | `数据代码生成` · `端到端分析` · `数据理解与探索` · `统计与因果` · `代码与研究仓库` · `多源与异构数据` · `回答质量` · `执行成功` · `轨迹质量` · `效率与成本` · `可执行验证` · `LLM Judge` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.25928v1) · [🌐 项目](https://speedai.com/research/codar-bio-bench) · [📊 结构化结果 JSON](../data/results/codar-bio-bench.json) · [📚 引用 1](https://openalex.org/W7252632291) |
| **相关评测** | [AI4Sci-Bench](ai4sci-bench.md) · [FEAL](feal.md) · [LiveGeneBench](livegenebench.md) · [StructReveal-Bench](structreveal-bench.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/codar-bio-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/codar-bio-bench-light.svg" />
  <img alt="Codar-Bio-Bench 主轨道成绩对比图（Score_20 (0–100)）" src="../assets/charts/codar-bio-bench-light.svg" width="100%" />
</picture>

<sub>Score_20 (0–100) · 15 条已记录结果 · 7 个骨干模型 · 已记录最佳：91.76（Codar · (Medium) / GPT-6.3 Astra） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/codar-bio-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 原始材料阅读与来源核验

- **阅读状态**：已阅读原文全部正文及附录（含基准对比表 1、20 项组学任务表 2、8 套代理配置与主表 4–6、7 款模型表 7 及裁判校准/误差封顶/局限分析），并核验官方研究主页在线可访问；未独立复现实验。
- **核验来源**：
- [arXiv:2612.25928v1](https://arxiv.org/html/2612.25928v1) — `https://arxiv.org/html/2612.25928v1`
- [Official research page](https://speedai.com/research/codar-bio-bench) — `https://speedai.com/research/codar-bio-bench`
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与方法创新

Codar-Bio-Bench 的核心**测量对象**是自主智能体在真实多 GB 级公开生物信息学数据上开展**无预设唯一金标答案的开放式研究**，并产出在数据表、像素图表与执行日志三个层面彼此印证的科学交付物的能力。**相比**此前静态问答（LAB-Bench、GenomeQA）以及仅核对封闭数值或代码跑通的可执行基准（BixBench、BiomniBench-DA、ScienceAgentBench、OmicsBench、HyBioBench），Codar-Bio-Bench 覆盖 6 大组学领域的 20 项真实课题（单细胞、空间转录组、CODEX 成像、肿瘤基因组、表观/甲基化、eQTL、CRISPR、微生物组、CHM13 重复注释等，输入数据从 `0.39 MB` 跨至 `16.4 GB`，11 道中文 / 9 道英文提示），明确认可合理阴性或不确定性结论。

方法上，基准构建了**四信号证据落地多模态评分协议**：(1) 347 项任务特定研究准则（50 分）；(2) 62 个多模态图表审计单元（50 分），把代理生成的图像像素直接对照 `figure_data/` 源表数值检查伪造与标注偏差；(3) 具名误差封顶（error caps）与累积证据等级（L0–L3），严格通过（Strict）要求总分 `>=70`、证据等级 `L>=2` 且零核心方法错误或伪造；(4) 基于代码核验日志原句引用的轨迹过程分（Traj.，0–100）及词元/时长效率统计。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 评测协议与公平比较控制

在**评测协议**方面，每项任务提供完整本地预置组学数据集与 2 小时墙钟预算，要求交付完整报告、脚本、`figure_data/` 源表与可视化图像包，全部分数按全集 20 题全分母均值（`Score_20`）报告，未交付题计零分；全部自动化研究与多模态图表判定统一固定由 `gpt-6.1-sol` 执行。

为实现跨框架与跨模型的正交**公平比较**，实验拆分为两条受控轴线：(1) **表 4 代理框架对照轴**——固定骨干模型为 `DeepSeek-V4.1-Flash-1017`，横向比较 8 套通用与科研智能体框架（Codar、Codex、Claude Code、OmicOS、open-science、OpenScience、EvoScientist、Wisp Science）；(2) **表 7 基础模型对照轴**——固定统一 `Codar` 通用配置（256K 上下文），横向比较 7 款前沿模型（GPT-6.3-Astra、Kimi-K3.1-Pro、GLM-5.4、DeepSeek-V4.1-Flash-1017、Hy4、Qwen4-Max、MiniMax-M4，全部达成 20/20 有效交付）。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 定量证据与核心结果

- **证据来源**：https://arxiv.org/html/2612.25928v1（Table 7; Table 4）
- **实验条件**：表7：Codar-Bio-Bench（v0.6.0）全部 20 项开放式生物信息研究任务（覆盖 6 大组学领域、0.39 MB–16.4 GB 本地数据、11 中 / 9 英、单题 2 小时预算），统一运行于 Codar 通用框架（256K 上下文，全部 20/20 有效交付），采用 gpt-6.1-sol 四信号多模态评分协议，报告总分 Score_20（研究 50 + 图表 50 经封顶）、研究分 Res.、图表分 Fig.、严格通过题数 Strict（S>=70 且 L>=2 且无核心误差）、L3 题数、轨迹分 Traj.、均值词元与耗时。

| 系统 / 模型 | Score_20 | Res. (/50) | Fig. (/50) | Strict (/20) | L3 (/20) | Traj. (/100) | Tok. (M) | Min |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| GPT-6.3-Astra (Medium) | 91.76 | 43.59 | 48.18 | 17 | 11 | 84.12 | 0.701 | 9.65 |
| Kimi-K3.1-Pro (High) | 82.45 | 42.70 | 39.75 | 15 | 9 | 76.62 | 4.448 | 33.27 |
| GLM-5.4 (Max) | 80.74 | 41.64 | 39.10 | 13 | 7 | 74.62 | 11.828 | 39.37 |
| DeepSeek-V4.1-Flash-1017 (High) | 79.32 | 40.14 | 39.18 | 13 | 4 | 65.25 | 12.122 | 24.96 |
| Hy4 (High) | 76.15 | 39.54 | 36.61 | 13 | 5 | 68.75 | 5.938 | 33.94 |
| Qwen4-Max (High) | 74.73 | 38.70 | 36.78 | 12 | 4 | 73.12 | 6.358 | 24.67 |
| MiniMax-M4 (High) | 72.39 | 38.14 | 34.26 | 10 | 2 | 61.75 | 7.596 | 29.76 |

- **前沿模型在 Score_20 已逼近饱和，但高阶证据等级 L3 仍具区分度**：表 7 中 `GPT-6.3-Astra` 在 Codar 内以 `91.76` 分遥遥领先（图表核验高达 `48.18/50`，严格通过 `17/20 = 85%`，且仅耗 `0.701M` tokens 与 `9.65 min`，词元效率较 `GLM-5.4` 高 `16.9×`），但最高 L3 完整证据等级仍仅 `11/20`（`55%`），`Kimi-K3.1-Pro`（`82.45`）为 `9/20`，其余模型均在 `2–7/20`。
- **固定骨干下代理框架差距超过 34 分（表 4）**：在 `DeepSeek-V4.1-Flash-1017` 上，8 套框架得分跨度从 `Codar`（`79.32`，13/20 Strict）与 `Codex`（`76.97`，12/20 Strict，L3 最高 `6/20`）一路降至 `Claude Code`（`68.58`）、`OmicOS`（`66.43`）、`open-science`（`63.69`）、`OpenScience`（`63.00`）、`EvoScientist`（`53.01`）与 `Wisp Science`（`44.70`，2/20 Strict，消耗高达 `51.715M` tokens）。
- **通用编程框架反超多数专有科研框架**：在固定同一骨干时，通用 CLI `Codex`（`76.97`）与 `Claude Code`（`68.58`）均击败全部五套早期批次专有科研智能体（`44.70–66.43`）。
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 结论边界、混杂因素与未覆盖缺口

本基准结果的**结论边界**与主要**混杂**因素如下：**第一**，全部 347 项研究准则与 62 个图表核验均由单一 `gpt-6.1-sol` 多模态裁判评分，使同家族 `GPT-6.3-Astra` 的 `91.76` 高分存在潜在同源裁判偏好风险；**第二**，任务总量仅 20 题（单题权重达 5%），统计检验效能受**限制**，且表 7 的 `Codar` 为基准作者自研参考框架；**第三**，表 4 中后五套科研智能体（OmicOS 至 Wisp Science）取自早期批次归档而非与前三套完全同步重跑，且附录 E 显示第八款模型 `Claude-Opus-5-5` 在部分生信任务上因安全策略限制未完整计入主表 7；**第四**，20 项公开组学数据集均属历史已发布资源，尚未设置严格截断期后的前瞻盲测。

**未覆盖**的评估**缺口**与**下一步**对照建议：引入跨厂商多裁判集成（如 Gemini 4 / Claude 5 裁判对照 `gpt-6.1-sol`）并公布人工生信专家盲审相关性，将全部 8 套框架同步至同一归档版本重跑，并将题库扩展至 60+ 项截断期后新发布组学队列以抑制 `Score_20` 接近 92 分的顶部压缩。
<!-- EVIDENCE:limitations:END -->
