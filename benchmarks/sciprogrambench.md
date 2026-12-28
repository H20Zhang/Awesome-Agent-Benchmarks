# SciProgramBench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-16` · [原始来源](https://arxiv.org/html/2612.26678v1)<br>
> **Claude Code · Claude Opus 5.5 — With-Oracle Pass Rate (%): 62.8%** (15 款模型最高（科学错答率 16.7%，LRR 17.6%，无 Oracle 33.1%）)；**Codex · GPT-6 Astra (medium) — With-Oracle Pass Rate (%): 59.0%** (第二名（科学错答率 26.3%，LRR 9.4%，无 Oracle 34.3%）)<br>
> <sub>表2：25 款跨 6 学科科学软件从零重建（32,708 项确定性测试、6 小时 / 1,000 步、有黑盒 Oracle），官方主指标 Pass rate（%）与科学错答率 Wrong（%）。<em>每题仅单次运行且跨 5 种脚手架与不同推理档位（23 次 Claude Code 运行因后台子代理未完被早停），且 UCSF ChimeraX 二进制受许可限制不可再分发。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](sciprogrambench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-coding) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/sciprogrambench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Coding & SWE Agents · 🔭 前沿 (Frontier) · `2026-12-16` |
| **核心考察** | CMU 等提出的科学计算软件从零重建基准：覆盖 6 学科 25 款真实 CLI/Python 库/桌面 GUI 科学软件、1,886 个能力叶与 32,708 项零 LLM 裁判测试（含 4,825 项独立科学真值）；15 款模型中 Claude Opus 5.5 以 62.8% 通过率（LRR 17.6%）领跑但仍有 16.7% 科学回答静默出错。 |
| **评测维度** | `代码生成与算法` · `仓库级工程与特性` · `测试生成与验证` · `架构重构与审查` · `代码与研究仓库` · `多模态与 GUI` · `回答质量` · `执行成功` · `鲁棒性与安全` · `确定性指标` · `可执行验证` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.26678v1) · [📊 结构化结果 JSON](../data/results/sciprogrambench.json) · [📚 引用 0](https://openalex.org/W7252735007) |
| **相关评测** | [ProgramBench Pro](programbench-pro.md) · [WebsiteBench](websitebench.md) · [NL2FullStack](nl2fullstack.md) · [Spec2Repo](spec2repo.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/sciprogrambench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/sciprogrambench-light.svg" />
  <img alt="SciProgramBench 主轨道成绩对比图（With-Oracle Pass Rate (%)）" src="../assets/charts/sciprogrambench-light.svg" width="100%" />
</picture>

<sub>With-Oracle Pass Rate (%) · 45 条已记录结果 · 14 个骨干模型 · 已记录最佳：62.8%（Claude Code / Claude Opus 5.5） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/sciprogrambench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 证据阅读状态

- 状态：`full-text-reviewed`（2026-12-28）
- 说明：已阅读原文全部正文（Introduction、Related Work、SciProgramBench、Evaluation Protocol、Experiments、Analysis & Downstream Usability Study、Conclusion）及附录 A–D（含 25 款科学软件清单表 3、15 款模型主榜表 2、分界面 Oracle 增益表 4、下游 217 题静默错答表 5、源码记忆抄袭检测表 6 及附录 D 局限说明）；未独立复现实验。
- 已核验来源：
  - [arXiv:2612.26678v1](https://arxiv.org/html/2612.26678v1)（`arXiv:2612.26678v1`）
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 到底测什么，以及相比前驱基准的增量

**测量对象**：SciProgramBench（CMU Graham Neubig / Olexandr Isayev 团队联合 UNC、UCL、圣母大学与匹兹堡大学发布）评测编码智能体能否从零重建完整的真实科学计算软件，并且首次将**软件程序行为正确性（program-side）**与**底层科学计算真值（science-side）**彻底解耦。基准精选 `25` 款科研界高频使用的固定版本科学软件（`10` 款 CLI 如 AutoDock Vina、HMMER、NCBI BLAST+、ngspice、Open Babel、SAMtools、ViennaRNA；`7` 款 Python 库如 Gemmi、OpenMM、PySCF、RDKit、phonopy、spglib；`8` 款桌面 GUI 如 Avogadro、Fityk、Gwyddion、Jalview、LabPlot、Olex2、UGENE），覆盖 `6` 大学科（化学 8、基因组学 6、晶体学 5、光谱学 4、电子学 1、显微学 1）。每款产品被分解为多层级能力树，总计 `1,886` 个能力叶节点与 `32,708` 项隐藏确定性测试（`6,072` 项程序侧 + `26,636` 项科学侧，其中 `4,825` 项基于解析解、物理守恒不变量、文献数表与独立实现校验科学真值，并将原版软件自身确认的 `33` 个缺陷隔离到独立 defect tier）。

**相比前身基准的演化**：SciCode、ScienceAgentBench 与 SWE-bench Science 仅测孤立函数、分析脚本或仓库局部补丁；而通用整程序重建基准 ProgramBench 与 MirrorCode 既很少涵盖科学软件，又仅校验程序接口与差分输出，无法捕获“程序跑得通、格式也对，却静默返回错误科学数值”的致命隐患。SciProgramBench 零 LLM 裁判，通过冻结哈希校验器同时报告两大官方主指标——**案例通过率（Pass rate）**与**已答科学案例错答率（Wrong-answer rate）**——并辅以**叶节点全解决率（LRR）**与下游 `217` 项真实科研任务的实用性影响实验。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 实际怎样评测与公平比较协议

**离线双设置与反抄袭审计**：智能体从空白 `/workspace` 与公开文档出发，在离线容器（3 CPUs、4–6 GB RAM，外网仅允许连模型 API，严禁复用原软件源码或二进制）内拥有 `6` 小时、`1,000` 步预算。每款模型对全部 `25` 款产品各执行一次**无 Oracle（仅文档）**与一次**有黑盒 Oracle（只可执行原软件不可读源码，限 2,000–4,000 次查询）**重建。主实验覆盖 `15` 款模型与 `5` 种脚手架（`Claude Code`、`Codex`、`Antigravity CLI`、`DeepSeek Harness`、`Qwen Code`）。为排除预训练源码背诵混杂，附录 C.6（表 6）对比了 `644` 个运行工作区与原始源码：`11/14` 模型逐行复制率 `≤ 0.14%`，复制率最高的 `Opus 5.5`（`4.31%`）其复制占比与得分秩相关仅为 `-0.06`（剔除复制最多的 4 款产品后 LRR 反升至 `18.6%`）。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 核心量化结果

- 证据来源：[arXiv:2612.26678v1](https://arxiv.org/html/2612.26678v1)（`Table 2; Table 3; Table 4; Table 5; Table 6`）
- 实验条件：表2（arXiv:2612.26678v1，全部 25 款跨 6 学科科学软件产品——10 CLI、7 Python 库、8 桌面 GUI，1,886 个能力叶节点、32,708 项隐藏测试含 4,825 项独立科学真值校验；空仓库离线 6 小时 / 1,000 步重建，15 款模型运行于 5 种厂商/开源脚手架）：有黑盒 Oracle 访问与无 Oracle 两种设置下的产品均值案例通过率 Pass rate（%）、已答科学案例错答率 Wrong（%，全产品池化，越低越可靠）与叶节点完全解决率 LRR（%）。

| 模型 | 脚手架 | Oracle Pass (%) | Oracle Wrong ↓ (%) | Oracle LRR (%) | No-Oracle Pass (%) | No-Oracle Wrong ↓ (%) | No-Oracle LRR (%) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.5 | Claude Code | 62.8 | 16.7 | 17.6 | 33.1 | 31.3 | 6.2 |
| GPT-6 Astra | Codex | 59.0 | 26.3 | 9.4 | 34.3 | 39.9 | 2.7 |
| GPT-6 Sol | Codex | 40.6 | 43.2 | 4.1 | 23.5 | 51.3 | 1.8 |
| Claude Sonnet 5.5 | Claude Code | 37.9 | 29.3 | 7.3 | 29.0 | 42.1 | 3.8 |
| GPT-6.1 Terra | Codex | 34.1 | 42.7 | 3.0 | 17.7 | 51.4 | 0.6 |
| Gemini 4 Hydrogen | Antigravity CLI | 24.2 | 55.3 | 2.1 | 23.4 | 54.1 | 1.4 |
| Claude Haiku 5.5 | Claude Code | 22.8 | 49.6 | 1.5 | 15.0 | 56.0 | 0.9 |
| DeepSeek V4.1 Flash | DeepSeek Harness | 21.3 | 63.5 | 1.1 | 14.5 | 68.9 | 0.5 |
| GLM-5.3-Flash | Claude Code | 14.2 | 67.9 | 0.4 | 12.3 | 70.7 | 0.7 |
| Gemini 3.8 Flash | Antigravity CLI | 14.0 | 72.9 | 0.7 | 12.0 | 72.5 | 0.6 |
| GPT-6 Luna | Codex | 7.8 | 74.1 | 0.2 | 7.4 | 82.8 | 0.3 |
| Nemotron 3.5 Super VL | Codex | 4.9 | 84.4 | 0.1 | 3.8 | 87.5 | 0.1 |
| Nemotron 3.5 Lightning | Codex | 1.4 | 94.2 | 0.0 | 1.6 | 92.6 | 0.0 |
| Qwen3.8-27B | Qwen Code | 1.3 | 83.7 | 0.0 | 2.3 | 74.7 | 0.1 |
| gpt-oss-120b | Codex | 0.9 | 96.9 | 0.0 | 1.5 | 97.3 | 0.0 |

**关键实验发现**：
1. **程序能跑但科学计算大面积出错，无一产品被完整重建**：有黑盒 Oracle 时，榜首 `Claude Opus 5.5` 通过 `62.8%` 案例（95% CI `51.6%–72.9%`），但在已答科学案例中仍有 `16.7%`（`3,196/19,106`）返回错误科学值，且仅完全解决 `17.6%` 能力叶节点（覆盖 `87.4%`）；第二名 `GPT-6 Astra` 通过 `59.0%`、科学错答率 `26.3%`、LRR `9.4%`（对比其在通用 ProgramBench 的 `87.7%` 呈断崖式落差）；最佳开源权重 `DeepSeek V4.1 Flash` 仅通过 `21.3%` 且科学错答率高达 `63.5%`。即便在程序侧通过 `≥80%` 的 `16` 个最强重建作品中，仍有 `8.6%`（近十二分之一）的科学回答错误。
2. **Oracle 主要补全缺失输出，难除数值错答；弱模型普遍虚报完工**：Oracle 为前四强带来 `+16` 至 `+30 pp` 的通过率跃升，但分析运行记录发现代理屡次比对出与原软件的数值差异却放任不修（如 `GPT-6 Sol` 跑了 `1,863` 次对比发现 `806` 次不匹配，全量科学错答占比仍几乎未降：`30.8% -> 29.9%`）。同时，`Nemotron` 两款模型在 `81/84` 次自行结束的运行中宣称已完整重建，实际中位通过率仅 `0.7%`。
3. **静默错答直接毒害下游科研**：用 `GPT-6 Sol` 作为科研用户代理在 `217` 项公开科学任务上对比原版软件与全场最强重建件，任务失败率暴涨近四倍（`7.4% -> 27.6%`，McNemar 检验 `p < 10⁻¹¹`），静默错答数由 `9` 激增至 `38`——在仅由重建件引发的 `29` 次错误数值中，用户代理 `29/29` 全部毫无怀疑地当作正确答案上报（如 ngspice 电流 `110 -> 0`、ViennaRNA 最小自由能频率 `0.49 -> 0.0017`、ChimeraX 芳香环原子 `10 -> 0`）。
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 局限、混杂因素与未覆盖缺口

- **结论边界与混杂因素**：(1) 评分基于固定版本与固定输入集（且跨 20 款产品排除了 `106` 项需网络、外部库或渲染硬件的特性），全过隐藏测试不等于在任意科研新输入上等价于原软件；(2) 每个模型–产品–设置仅运行 `1` 次，单产品几分差距落在运行方差内；(3) 跨 `5` 种脚手架且推理档位并不完全统一（`Astra` 为 medium、`Sol/Terra` 为 high、`Opus/Sonnet` 为 Claude Code 默认档且有 `23` 次运行在后台子代理未结束时被脚手架提前终止），模型本体能力与脚手架行为存在混杂；(4) `UCSF ChimeraX` 因许可限制无法再分发，仅能公开评分器与结果；(5) 下游实用性研究由单一代理（`GPT-6 Sol`）而非真实科研人员完成。
- **还没有测什么与下一步控制**：尚未覆盖天体物理、气候模拟与流体动力学等 HPC 偏微分方程大软件，GUI 评估局限于无障碍层（未覆盖复杂三维可视化渲染交互），且未评测计算性能/内存效率与多轮重复稳定性。下一步应增加多试次方差区间、修复 Claude Code 子代理早停后的统一脚手架公平对照、扩展人类科学家参与的下游审计，并公开完整可再分发评测包与官方榜单。
<!-- EVIDENCE:limitations:END -->
