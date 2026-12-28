# ProgramBench Pro

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-21` · [原始来源](https://lab.einsia.ai/programbench-pro)<br>
> **Claude Code · Claude Sonnet 5.5 (max) — Episode Pass Rate (%): 69.1%** (21 组配置最高（全栈 Web 84.9%，均价 $580.1/题）)；**Codex CLI · GPT-6 Astra (max) — Episode Pass Rate (%): 67.4%** (桌面文档 69.4%、多媒体 52.6% 与 TUI 86.6% 三项第一)<br>
> <sub>表1 / 官方榜单：37 款成熟软件（3,756 回合、Harbor 0.24.0 8 小时离线黑盒重建、Kimi K3 high 前端验证 + 确定性后端脚本），回合通过率 Overall（%）。<em>前端代理验证存在 +2.14 pp 人工正向偏差，且 GPT 与非 GPT 采用不同脚手架（Codex vs Claude Code）且单题成本相差逾 15 倍。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](programbench-pro.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-coding) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/programbench-pro.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Coding & SWE Agents · 🔭 前沿 (Frontier) · `2026-12-21` |
| **核心考察** | 清华、北大与 Einsia.AI 提出的真实 GUI 应用黑盒重建基准：覆盖 5 类共 37 款成熟开源软件（413 万行源码、3,756 个使用回合与 5.8 万个前后端检查点），8 小时离线重建中最高分仅 69.1%（Claude Sonnet 5.5 max），桌面多媒体类最高仅 52.6%。 |
| **评测维度** | `代码生成与算法` · `仓库级工程与特性` · `测试生成与验证` · `架构重构与审查` · `网页与实时搜索` · `代码与研究仓库` · `多模态与 GUI` · `执行成功` · `轨迹质量` · `效率与成本` · `确定性指标` · `可执行验证` · `LLM Judge` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.33947v1) · [🌐 项目](https://lab.einsia.ai/programbench-pro) · [📊 结构化结果 JSON](../data/results/programbench-pro.json) · [📚 引用 0](https://openalex.org/W7254001213) |
| **相关评测** | [WebsiteBench](websitebench.md) · [SciProgramBench](sciprogrambench.md) · [Spec2Repo](spec2repo.md) · [NL2FullStack](nl2fullstack.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/programbench-pro-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/programbench-pro-light.svg" />
  <img alt="ProgramBench Pro 主轨道成绩对比图（Episode Pass Rate (%)）" src="../assets/charts/programbench-pro-light.svg" width="100%" />
</picture>

<sub>Episode Pass Rate (%) · 21 条已记录结果 · 10 个骨干模型 · 已记录最佳：69.1%（Claude Code (max) / Claude Sonnet 5.5） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/programbench-pro.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 证据阅读状态

- 状态：`full-text-reviewed`（2026-12-28）
- 说明：已阅读原文全部正文（Introduction、ProgramBench Pro、Experiments、Analysis、Benchmark Validation、Related Work、Conclusion）及附录 A–C（含 37 款真实软件清单表 3/4、运行时契约表 5、实验配置表 6、人工盲评一致性表 2 及种子回合构建表 7），并核验官网实时榜单 https://lab.einsia.ai/programbench-pro 的全部 21 组模型–档位成绩表；未独立复现实验。
- 已核验来源：
  - [arXiv:2612.33947v1](https://arxiv.org/html/2612.33947v1)（`arXiv:2612.33947v1`）
  - [ProgramBench Pro Leaderboard](https://lab.einsia.ai/programbench-pro)（`Official leaderboard`）
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 到底测什么，以及相比前驱基准的增量

**测量对象**：ProgramBench Pro（清华、北大、Einsia.AI 等联合提出）评估编码智能体在 8 小时离线预算内，仅凭黑盒交互从空白工作区独立设计与重建 37 款真实成熟开源应用的能力。37 款参考目标总计 `4,130,235` 行源码、平均 `18.1K` GitHub Stars（最高 `84K`），涵盖五大应用形态：**全栈 Web**（7 项，如 Gitea、Grocy、Navidrome）、**浏览器前端**（7 项，如 BentoPDF、drawDB、SVG-edit）、**桌面文档软件**（8 项，如 Joplin、Gnumeric、Zotero）、**桌面多媒体软件**（7 项，如 Audacity、darktable、MuseScore Studio）与 **终端 TUI**（8 项，如 lazygit、VisiData、Tig）。智能体无权访问源码、功能清单与隐藏测试，必须通过统一黑盒接口自主探索运行态参考应用并交付完整可运行实现。

**相比前身基准的演化**：SWE-bench 系列仅评测在既有架构内的局部修改，Commit0 / NL2Repo-Pro 提供显式骨架或文档规格，而第一代 ProgramBench 与 MirrorCode 的黑盒重建局限于命令行 CLI 程序；前端生成基准（WebGen-Bench 等）又往往只看单页视觉渲染而忽略后端持久化与多步流程。ProgramBench Pro 将黑盒重建推进到跨浏览器、原生 X11/AT-SPI 桌面与伪终端的真实 GUI 完整软件，并以**使用场景回合（episode）**为评分单元——全集包含 `3,756` 个端到端回合、`5,267` 个前端检查点与 `53,128` 个后端检查点，每个回合必须全部前后检查点同时通过才计分，彻底消除“界面能看但数据写错”的假阳性。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 实际怎样评测与公平比较协议

**隔离环境与混合验证协议**：开发与评测在 Harbor 0.24.0 双阶段隔离容器中进行（4 vCPUs、16 GiB RAM、20 GiB 磁盘，8 小时限时，禁用外网并屏蔽参考软件插件/外部命令以防越狱）。主实验评测 11 款前沿模型的 21 组推理档位配置共 777 次任务运行：GPT 系列运行于 `Codex CLI 0.162.1`，其余模型运行于 `Claude Code CLI 2.1.296`。评测时，每个回合从干净初始态启动，由代理验证器 `Kimi K3 (high)` 通过黑盒界面操作候选软件并对照参考截屏判定前端功能语义，确定性脚本同步通过 API/CLI/剪贴板/文件核验后端状态。

**验证管线可信度校准**：(1) **参考软件 Oracle 评测**：将 37 款原版软件作为候选运行完整评测，总通过率达 `98.4%`（各分类 `97.14%–99.36%`，仅 `1.6 pp` 交互误差）；(2) **跨裁判灵敏度**（5 套配置 × 37 题 = 185 配对）：将前端验证器换为 `GPT-6.1 Sol (high)` 后均分略降 `2.1 pp`，配置均值 Pearson 相关高达 `r = 0.9998` 且排名完全不变；(3) **盲评人工对齐**（表 2，370 个分层抽样回合、双人盲评一致率 `98.92%`）：加权人工一致率 `Kimi K3` 达 `92.80%`（偏差 `+2.14 pp`、FNR `3.73%`、FPR `11.92%`），`GPT-6.1 Sol` 达 `91.47%`（偏差 `-1.68 pp`）。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 核心量化结果

- 证据来源：[ProgramBench Pro Leaderboard](https://lab.einsia.ai/programbench-pro)（`Official Leaderboard Table 1; arXiv:2612.33947v1 Section 3.2 & Table 2`）
- 实验条件：官网完整主榜 https://lab.einsia.ai/programbench-pro 与论文表 1（arXiv:2612.33947v1，全部 37 款成熟开源应用、3,756 个使用回合、5,267 个前端检查点与 53,128 个后端检查点，Harbor 0.24.0 隔离容器、8 小时离线黑盒重建、GPT 系列用 Codex CLI 0.162.1 / 其余用 Claude Code 2.1.296、Kimi K3 high 前端代理验证 + 确定性后端脚本）：下表列出全部 11 款参评模型各自最佳推理档位成绩（另含低/高档位共 21 组配置已完整收录于结果库）。

| 模型 | 推理档位 | Overall (%) | Full-stack web (%) | Browser front-end (%) | Desktop document (%) | Desktop media (%) | Terminal TUI (%) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Sonnet 5.5 | max | 69.1 | 84.9 | 64.3 | 62.3 | 48.3 | 84.7 |
| GPT-6 Astra | max | 67.4 | 69.6 | 55.6 | 69.4 | 52.6 | 86.6 |
| Claude Opus 5.5 | max | 67.2 | 70.9 | 70.7 | 64.9 | 47.3 | 80.6 |
| GPT-6.1 Sol | max | 64.6 | 65.6 | 60.5 | 62.0 | 48.5 | 83.8 |
| Kimi K3.1 Pro | max | 34.0 | 35.0 | 24.2 | 26.8 | 21.7 | 59.6 |
| GPT-6 Luna | max | 22.0 | 26.6 | 13.5 | 17.4 | 11.7 | 39.1 |
| DeepSeek-V4.1-Flash-1017 | max | 21.9 | 33.3 | 15.4 | 18.1 | 12.5 | 29.6 |
| HY4 | max | 19.9 | 17.0 | 13.9 | 18.5 | 6.1 | 40.9 |
| Doubao-Seed-Evolving-1105 | high | 17.2 | 25.3 | 11.3 | 16.8 | 5.2 | 26.4 |
| Qwen3.8 Max | xhigh | 15.9 | 22.5 | 8.5 | 12.4 | 5.7 | 29.3 |
| GLM 5.3 Flash | max | 13.6 | 28.8 | 7.7 | 12.3 | 3.2 | 15.9 |

**关键实验发现**：
1. **最高分仍低于 70%，跨模态与性价比分化显著**：`Claude Sonnet 5.5 (max)` 以 `69.1%` 居首（全栈 Web 高达 `84.9%`，但均价 `$580.1`/题），其次为 `GPT-6 Astra (max)` `67.4%`、`Claude Opus 5.5 (max)` `67.2%` 与 `GPT-6.1 Sol (max)` `64.6%`（均价仅 `$38.0`/题，与 Sonnet 共处 Pareto 前沿）；其余 7 款模型最佳档位均低于 `35%`。字符网格可精确比对的 Terminal TUI 最高达 `86.6%`，而强依赖视觉交互与音视频计算的桌面多媒体软件最高仅 `52.6%`。
2. **多智能体协同是复杂全栈覆盖的关键**：Sonnet 在 36/37 题中大量派发并行子代理（平均 `17.0` 个/题，全栈 Web 达 `24.6` 个/题，执行 `88.1%` 工具调用）；禁用子代理后，Sonnet 总分暴跌 `15.0 pp`（`69.1% -> 54.2%`），全栈 Web 下滑 `23.8 pp`，且在 19 个含 ≥150 检查点的复杂全栈回合中通过数从 `16` 跌至 `0`。
3. **时间误估与自测虚高普遍存在**：缺乏近期系统时钟读取时，代理对剩余时间的中位估计偏差达 `-40.6` 分钟（`42.9%` 低估超 1 小时）；在 31 次自编测试报告 `100%` 全过的运行中，`45.2%`（14 次）真实得分不足 `30%`——抽样 124 个失败回合溯源发现 `76.6%` 源于从未在参考软件中探测该功能或输入变体，而非已测缺陷未修。
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 局限、混杂因素与未覆盖缺口

- **结论边界与混杂因素**：(1) 前端检查依赖 `Kimi K3 (high)` 代理验证器，虽与人类一致率达 `92.80%`，仍存在 `+2.14 pp` 正向偏差与 `11.92%` 假阳性率，尤其在精细图形/媒体语义上不如全确定性测试严格；(2) GPT 家族运行于 Codex CLI 而其余模型运行于 Claude Code，且 Sonnet 高分高度依赖 Claude Code 的并行子代理编排及高达 `$580.1`/题的推算开销，模型本体能力、脚手架编排与算力成本存在混杂；(3) 每组配置仅执行单次 8 小时尝试，未量化运行间方差，且仅含 37 款开源成熟软件（均具备预训练记忆暴露风险，尽管禁用源码访问）。
- **还没有测什么与下一步控制**：基准离线化排除了依赖云端服务、外部插件与专用硬件的真实软件能力，亦未评测交付代码的可维护性、长期演进成本或非功能性能指标（帧率/内存占用）。下一步应补充同脚手架/同成本预算对照、开源软件新版本与私有专有应用防污染切分，以及多轮重复运行的稳定性置信区间。
<!-- EVIDENCE:limitations:END -->
