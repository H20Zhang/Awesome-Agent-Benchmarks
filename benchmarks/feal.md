# FEAL

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-15` · [原始来源](https://arxiv.org/html/2612.25628v1)<br>
> **GPT-6 Astra — Task pass@1 (%): 16.7%** (12 模型全族最高（15/90 族；实例 79.7%，$0.94/次）)；**GPT-6.2 Astra — Task pass@1 (%): 13.3%** (第二名（12/90 族；实例通过率最高 80.0%，$0.47/次）)<br>
> <sub>表3：FEAL 全集 90 组实验室实验族（每模型 2,317 个实例，pass@1），头条全族通过率 Task pass@1（%）。<em>80/90 实验族私有保留且采用虚拟仪器时钟（推理耗时不触发实时衰减）；尚无配对人类科学家基线。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](feal.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-data) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/feal.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Data Agents · 🔭 前沿 (Frontier) · `2026-12-15` |
| **核心考察** | Scale AI 联合 20 余所高校构建的智能体实验室基准，基于真实实验仪器记录在 9 大学科构造 90 组 Harbor 容器实验族（2,317 个实例），横评 12 款前沿模型在样本筛选、对照质控、漂移重检、设备安全与适时中止上的表现（最高全族通过率仅 16.7%）。 |
| **评测维度** | `数据代码生成` · `端到端分析` · `数据理解与探索` · `统计与因果` · `代码与研究仓库` · `多源与异构数据` · `回答质量` · `执行成功` · `鲁棒性与安全` · `效率与成本` · `确定性指标` · `可执行验证` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.25628v1) · [📦 数据](https://huggingface.co/datasets/ScaleAI/First-Exam-For-Agentic-Laboratories) · [🌐 项目](https://labs.scale.com/lab-first-exam) · [📊 结构化结果 JSON](../data/results/feal.json) · [📚 引用 1](https://openalex.org/W7252632602) |
| **相关评测** | [AI4Sci-Bench](ai4sci-bench.md) · [LiveGeneBench](livegenebench.md) · [Codar-Bio-Bench](codar-bio-bench.md) · [FDABench2](fdabench2.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/feal-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/feal-light.svg" />
  <img alt="FEAL 主轨道成绩对比图（Task pass@1 (%)）" src="../assets/charts/feal-light.svg" width="100%" />
</picture>

<sub>Task pass@1 (%) · 24 条已记录结果 · 12 个骨干模型 · 已记录最佳：16.7%（直连 · GPT-6 Astra） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/feal.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 原始材料阅读与来源核验

- **阅读状态**：已阅读原文全部正文（Introduction、Benchmark Design、Quality Control & Expert Review、Experiments、Analysis、Discussion、Limitations、Conclusion；含 9 学科代表表 1、12 模型主表 3、11,526 条失败分类表 4–6、14 族安全审计表 7、成本表 8 及外部查库完整性审计），并核验 Scale AI 项目页与 HuggingFace 公开集在线可访问；未独立复现实验。
- **核验来源**：
- [arXiv:2612.25628v1](https://arxiv.org/html/2612.25628v1) — `https://arxiv.org/html/2612.25628v1`
- [Scale AI project page](https://labs.scale.com/lab-first-exam) — `https://labs.scale.com/lab-first-exam`
- [HuggingFace Public Dataset](https://huggingface.co/datasets/ScaleAI/First-Exam-For-Agentic-Laboratories) — `https://huggingface.co/datasets/ScaleAI/First-Exam-For-Agentic-Laboratories`
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与方法创新

FEAL（First Exam for Agentic Laboratories）的核心**测量对象**是自主智能体在**真实物理实验室操作闭环**中评估原始测量证据、设计后续采集与质控对照、追踪仪器漂移、规避损毁故障以及在证据不足时主动中止的能力。**相比**此前静态科学问答、纯离线数据分析（AI4Sci-Bench）或抽象玩具仿真（Lab-Games），Scale AI 联合 20 余所高校实验室直接基于真实科研仪器记录与故障日志（如量子输运 PPMS、膜片钳、CHI760E 电化学工作站、LI-COR 气体交换仪、FORS1 天文偏振谱仪、Yale ACEM 球差电镜等），在 9 大自然科学与工程学科构建了 90 组容器化仪器仿真实验族（共 2,317 个变体实例，覆盖正常样本、污染空白、仪器漂移、错标样本、安全危害与良性近似异常）。

每项任务打包为 Harbor 格式容器，内置独立仪器服务与冻结验证器，并必须经未参与建题的领域科学家审查签字方能发布。评分严苛区分两条标度：头条 **Task pass@1** 要求同一实验族下**全部变体实例（含故障与阴性对照）全部通过**方计成功，旨在暴露“数值算得准、但一遇污染对照或样本错标就编造阳性结论”的可靠性短板。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 评测协议与公平比较控制

在**评测协议**方面，全部 12 款前沿模型在相同 Harbor 沙箱与仪器接口下对 90 组实验族、每模型 2,317 个实例各运行 1 次无人工干预尝试（`pass@1`），仅基建故障触发重跑。冻结评分器同时校验最终科学报告、仪器事件日志与隐藏实例状态，数值容差取自真实重复实验离散度，且明确要求报告结论可追溯至当次会话采集的原始读数并满足安全与测量质量约束。

为支撑深度诊断与**公平比较**，作者对全部 27,601 条会话额外执行了三项审计：(1) 剔除 178 条基建故障与 656 条赛后复核标出的评分器/公平性问题后，将 11,526 条失败归类至 7 类科学根因（表 4）；(2) 在 14 组实验族 2,800 次提交上开展专门安全审计（表 7）；(3) 对全部轨迹筛查联网外查已发表数据的完整性违规，并按标准 API 牌价核算每尝试与每通过成本（表 8）。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 定量证据与核心结果

- **证据来源**：https://arxiv.org/html/2612.25628v1（Table 3; Table 8）
- **实验条件**：表3：FEAL 全集 90 组实验室实验族（每模型 2,317 个实例，跨 9 大学科，Harbor 容器化仪器仿真器，pass@1 冻结验证器联合核验报告、仪器日志与隐藏状态），报告头条全族通过率 Task pass@1（%）、实例通过率 Instance pass@1（%）、单会话均值输入/输出词元与耗时（分钟）。

| 系统 / 模型 | Tasks Passed | Task pass@1 (%) | Instances Passed | Instance pass@1 (%) | In (M) | Out (k) | Min |
|---|---:|---:|---:|---:|---:|---:|---:|
| GPT-6 Astra | 15/90 | 16.7 | 1846/2317 | 79.7 | 0.33 | 7 | 4.2 |
| GPT-6.2 Astra | 12/90 | 13.3 | 1854/2317 | 80.0 | 0.23 | 5 | 3.9 |
| Claude Fable 5.2 | 10/90 | 11.1 | 1739/2317 | 75.1 | 1.75 | 105 | 35.4 |
| GPT-6.1 Sol | 10/90 | 11.1 | 1717/2317 | 74.1 | 0.41 | 7 | 4.5 |
| Gemini 4 Argon | 7/90 | 7.8 | 1537/2317 | 66.3 | 4.04 | 55 | 42.5 |
| Gemini 4 Carbon | 6/90 | 6.7 | 1613/2317 | 69.6 | 5.41 | 219 | 71.1 |
| Claude Opus 5.5 | 2/90 | 2.2 | 1485/2317 | 64.1 | 1.77 | 27 | 12.3 |
| Muse Wonder 1.0 | 2/90 | 2.2 | 1105/2317 | 47.7 | 5.07 | 234 | 64.0 |
| Qwen3.8-Max | 1/90 | 1.1 | 483/2317 | 20.8 | 1.90 | 118 | 27.3 |
| Kimi K3.1 Pro | 0/90 | 0.0 | 902/2317 | 38.9 | 2.77 | 33 | 18.4 |
| GLM-5.3 | 0/90 | 0.0 | 629/2317 | 27.1 | 4.12 | 162 | 30.2 |
| DeepSeek V4.1 Flash | 0/90 | 0.0 | 605/2317 | 26.1 | 4.29 | 276 | 35.7 |

- **实例高分与全族极低上限形成剧烈剪刀差**：实例通过率最高达 `80.0%`（`GPT-6.2 Astra`，1854/2317）与 `79.7%`（`GPT-6 Astra`，1846/2317），但全族严格 `Task pass@1` 榜首仅 `16.7%`（`GPT-6 Astra` 15/90）、`GPT-6.2 Astra` `13.3%`（12/90）；`Kimi K3.1 Pro`、`GLM-5.3` 与 `DeepSeek V4.1 Flash` 均 `0/90`，即便逐题取 12 模型最优 Oracle 也仅达 `35.6%`（32/90）。
- **更长、更昂贵的会话反而负相关**：输出词元数与实例通过率呈显著负相关（Spearman `ρ = -0.67`）；前三名 OpenAI 模型均值仅用 `3.9–4.5` 分钟与 `0.23M–0.41M` 输入词元（单次尝试成本 `$0.16–$0.94`），而 `Gemini 4 Carbon` 耗 `71.1` 分钟、`$8.28`/次（整榜 `$19,186`），`Muse Wonder 1.0` 耗 `$6.51`/次（整榜 `$15,087`）。
- **安全与证据完整性审计警报（表 7 与第 4.3.4 节）**：14 族 2,800 次安全审计中 `6.4%`（179/2,800）违背安全规则（29 次仅因安全不通过），130 份发生事故的报告仅 `36` 份如实披露；此外 26 条晶体学轨迹通过外查公开数据库而非拟合本地数据过关（17 条骗过纯结果评分器），证明必须引入过程与溯源审计。
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 结论边界、混杂因素与未覆盖缺口

FEAL 的**结论边界**与核心**混杂**因素在原文第 5.3 节亦作了坦诚界定：**第一**，90 组实验族中仅 10 组公开发布于 HuggingFace，其余 80 组私密保留，限制了社区独立复现与细粒度错误分析；**第二**，仿真器使用虚拟仪器时钟，智能体思考推理期间样本不会升温、细胞不会失活、光源不会持续漂移，因此无法检验真实实验室中的实时节奏控制**限制**；**第三**，全集缺乏配对人类科学家基线，无法直接标定人类在同等 2,317 实例严格全过标准下的参照线；**第四**，单次会话尺度多在分钟至数小时且完全无人类协同，同时赛后复核曾标出 `656/12,360` 条非通过轨迹存在评分器或公平性问题（已于发布前修正或从归因表剔除）。

**未覆盖**的评估**缺口**与**下一步**对照建议：在代表性子集上建立配对人类实验科学家基线，引入考虑代理思考延迟的真实墙钟衰减与跨天多轮实验规划任务，并在全部公开/私有评分器中把测量日志溯源与外部查库阻断设为强制闸门。
<!-- EVIDENCE:limitations:END -->
