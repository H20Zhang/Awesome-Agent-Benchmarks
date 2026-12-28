# DuplexCUA-Bench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-19` · [原始来源](https://arxiv.org/html/2612.32416v2)<br>
> **Gemini 4 Live — EN Web Pass Rate (%): 51.8%** (英文 Web 最高（无辅助 33.5%，但 macOS 跌至 11.3%）)；**GPT-Live 1.1 (Astra) — EN macOS Pass Rate (%): 47.8%** (英文 macOS 最高（Web 46.6%、旁白抗干扰 71.7%，但急停仅 13.3%）)；**Cascade (Qwen3.8-27B) — EN Web Unassisted (%): 44.4%** (无辅助自主成功率与中文 Web（42.8%）并列最高，Web 总分 44.9%)<br>
> <sub>表 3–4：DuplexCUA-Bench 英文 Web 真人录音全集（421 题，15 自托管应用，AX-tree 元素级动作）与英文 macOS 真人录音（274 题），总通过率（%）。<em>主评测采用无障碍树元素级 GUI 接口而非纯像素点击；口语回复与求助判定依赖 GPT-6.1-Terra 裁判，第 5 节 Skydive 仅评测 589/695 子集。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](duplexcua-bench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-gui) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/duplexcua-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Computer-Use & GUI Agents · 🔭 前沿 (Frontier) · `2026-12-19` |
| **核心考察** | 英中双语全双工语音电脑操控基准，覆盖 15 个自托管 Web 应用（英中各 421 题）与 14 款原生 macOS 应用（英文 274 题），采用真人语音录制与状态触发式实时打断，揭示 9 套语音代理在 Web 上最高仅 51.8%、macOS 上最高仅 47.8%。 |
| **评测维度** | `桌面操作系统操控` · `网页交互执行` · `环境状态核验` · `动态界面与安全鲁棒` · `长程多步界面规划` · `对话与长期历史` · `网页与实时搜索` · `多模态与 GUI` · `多源与异构数据` · `执行成功` · `轨迹质量` · `鲁棒性与安全` · `效率与成本` · `确定性指标` · `可执行验证` · `LLM Judge` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.32416v2) · [💻 代码](https://github.com/cybopal/full-duplex-cua-bench) · [📦 数据](https://huggingface.co/datasets/cybopal/full-duplex-cua-bench) · [🌐 项目](https://lab.cybopal.com/full-duplex-cua-bench) · [📊 结构化结果 JSON](../data/results/duplexcua-bench.json) · [📚 引用 1](https://openalex.org/W7253977793) |
| **相关评测** | [DuplexGUI](duplexgui.md) · [OSWorld 2.0](osworld-2.md) · [DeepWork](deepwork.md) · [MyPCBench](mypcbench.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/duplexcua-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/duplexcua-bench-light.svg" />
  <img alt="DuplexCUA-Bench 主轨道成绩对比图（Overall Pass Rate (%)）" src="../assets/charts/duplexcua-bench-light.svg" width="100%" />
</picture>

<sub>Overall Pass Rate (%) · 23 条已记录结果 · 9 个骨干模型 · 已记录最佳：51.8%（Full-Duplex Live Voice / Gemini 4 Live） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/duplexcua-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部正文（Introduction、Benchmark Design、Evaluation Protocol、Main Results 表 3–4 与五维拆解、Section 5 Native Interface / Skydive 对比、Discussion & Limitations）及附录细节，并核验项目主页、GitHub 与 HuggingFace 数据集在线可访问；未独立复现实验。

[arXiv:2612.32416v2](https://arxiv.org/html/2612.32416v2) · [Project page](https://lab.cybopal.com/full-duplex-cua-bench) · [Official GitHub](https://github.com/cybopal/full-duplex-cua-bench) · [HuggingFace Dataset](https://huggingface.co/datasets/cybopal/full-duplex-cua-bench)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

DuplexCUA-Bench 以**真实人类口语流与实时电脑图形界面执行并发耦合下的全双工语音电脑操控能力**为测量对象，系统检验语音电脑代理能否在持续操作浏览器或桌面应用的过程中，正确处理口误停顿、中途改需求、进度追问、旁人闲聊干扰以及紧急叫停。

- **1,116 项双语跨平台样本与状态触发播音**：基准构建于 **15 个自托管 Web 应用**（111 项基础任务派生 **421 项英文 + 421 项中文**样本）与 **14 款原生 macOS 应用**（91 项基础任务派生 **274 项英文**样本）之上，全集共 1,116 条评测项。与纯合成音频不同，作者邀请 **16 位英语母语者与 6 位普通话母语者**完成真实人声录制（并配套提供 `Qwen3-TTS` 合成版本以便消融）。所有样本按 **6 大交互组、14 种细粒度类型**组织：基线（Baseline）、不流畅开场（停顿/口误自我纠正）、执行中目标变更（修改/追加/撤销/切换/插单）、同目标交互（进度询问/附和）、旁白与背景语音干扰（Side-talk / Background）以及急停（Stop）；打断语音并非按固定秒数盲目播放，而是由真实应用状态变化触发，确保打断精准落在执行中途。
- **相比既有基准**：相比仅使用合成 TTS、依赖文本/框架路由的 [DuplexGUI](duplexgui.md) 及纯文本静态桌面基准 [OSWorld-Verified](osworld-verified.md)、[MacArena](macarena.md)，DuplexCUA-Bench 首次同时提供真人录音、英中双语、原生 macOS 与开源数据/代码全套资产，并通过五维正交指标把“是否完成任务”与“是否误把旁人对话当指令、是否依赖人工介入兜底”彻底拆解。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

DuplexCUA-Bench 在统一元素级无障碍树（AX-tree）GUI 接口与五维评分契约下，横向评测 **9 套端到端全双工实时语音模型、级联语音代理与开源全模态路由方案**，保证跨平台与跨架构的公平比较。

- **统一接口与五维评估体系**：主表 3–4 覆盖 `Gemini 4 Live`、`Qwen3.8-Omni-Flash-Realtime`、`GPT-Live 1.1 (Astra)`、`GPT-Live 1.1 (Luna)`、`GPT-Realtime 2.1`、`Grok Voice 3.0`、`Seeduplex`、经典级联 `Cascade (Qwen3.8-27B)` 及开源 `Omni route (Qwen3-Omni-30B)`。所有系统共享同一套元素级 AX-tree 浏览器/macOS 动作原语；GUI 终态由确定性程序化脚本校验，口语回复质量与是否求助人类则由 `GPT-6.1-Terra` 裁判打分。五项核心维度依次衡量：任务成功（`Overall` 与无辅助 `Unassisted`）、动作调整（`Action Adjustment`，135 项改口/急停题）、响应性（响应率与精确中位延迟）、交互选择性（基线能过的旁白干扰题维持通过率）以及自主性（无辅助通过占总通过比）。
- **与原生界面 Skydive 的分轨界限**：论文第 5 节另行评测了带原生视觉/语音界面的 `Skydive`，但由于环境兼容原因仅覆盖 589/695 项保留子集（总分 78.4%，Web 74.1%、macOS 85.0%），与主表 9 套系统的完整分母和 AX-tree 接口不可混排。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表 3 与表 4：DuplexCUA-Bench 真人录音全量评测（英文 Web 421 题、15 自托管应用；英文 macOS 274 题、14 原生应用；AX-tree 元素级 GUI 动作、状态触发式语音播放），同步报告英文 Web 总通过率、无辅助通过率、动作调整率、旁白干扰通过率、急停通过率与英文 macOS 总通过率（%）。

| 模型 / 系统 | EN Web Overall (%) | EN Web Unassisted (%) | Action Adjustment (%) | Side-Talk (%) | Stop (%) | EN macOS Overall (%) |
|---|---|---|---|---|---|---|
| Gemini 4 Live | 51.8 | 33.5 | 58.9 | 48.3 | 86.7 | 11.3 |
| Qwen3.8-Omni-Flash-Realtime | 47.3 | 40.1 | 50.6 | 6.7 | 83.3 | 23.0 |
| GPT-Live 1.1 (Astra) | 46.6 | 32.1 | 16.1 | 71.7 | 13.3 | 47.8 |
| GPT-Realtime 2.1 | 45.6 | 41.6 | 57.2 | 20.0 | 86.7 | 14.6 |
| Cascade (Qwen3.8-27B) | 44.9 | 44.4 | 60.0 | 30.0 | 93.3 | 27.4 |
| Grok Voice 3.0 | 43.5 | 40.9 | 53.3 | 20.0 | 76.7 | 17.2 |
| GPT-Live 1.1 (Luna) | 37.1 | 34.4 | 4.4 | 60.0 | 3.3 | 33.9 |
| Seeduplex | 27.8 | 23.8 | 25.6 | 21.7 | 63.3 | 10.2 |
| Omni route (Qwen3-Omni-30B) | 12.8 | 11.6 | 7.2 | 13.3 | 16.7 | 3.6 |

表 3 与表 4 暴露出实时语音电脑代理在跨平台与双工权衡上的四项突出规律：
- **全员受困于半数天花板且平台分化剧烈**：英文 Web 真人录音上 `Gemini 4 Live` 以 **51.8%** 居首（`Qwen3.8-Omni-Flash-Realtime` 47.3%、`GPT-Live 1.1 Astra` 46.6%、`GPT-Realtime 2.1` 45.6%、`Cascade Qwen3.8-27B` 44.9%），但换到原生 macOS（274 题）后排名彻底洗牌：`GPT-Live 1.1 (Astra)` 以 **47.8%** 遥遥领先，而 Web 冠军 `Gemini 4 Live` 暴跌至 **11.3%**。
- **“听得见急停”与“滤得掉闲聊”呈尖锐反向权衡**：`GPT-Realtime 2.1` 与 `Qwen3.8-Omni-Flash-Realtime` 急停通过率高达 **86.7%** 与 **83.3%**（动作调整 57.2%/50.6%），却在旁白干扰下全面崩盘（`Side-Talk` 仅 **20.0%** 与 **6.7%**，交互选择性仅 1/20 与 0/19）；相反，`GPT-Live 1.1 (Astra)` 抗旁白干扰高达 **71.7%**（选择性 18/22），却因输入转写抑制导致急停仅 **13.3%**（30 题仅过 4 题）、动作调整仅 **16.1%**。
- **级联基线在自主性与中文 Web 上依然坚挺**：看似传统的 `Cascade (Qwen3.8-27B)` 在英文 Web 上取得全场最高的无辅助成功率（**44.4%**，自主性 187/189）、最高动作调整（**60.0%**）与最高急停（**93.3%**），并在中文 Web 421 题上以 **42.8%** 与 `GPT-Realtime 2.1` 并列第一，说明端到端全双工模型虽降低延迟（3.9–6.3 s 对比级联 13.43 s），但在工具执行稳定性上尚未全面超越级联管线。

[arXiv:2612.32416v2](https://arxiv.org/html/2612.32416v2)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

DuplexCUA-Bench 首次把真人语音全双工打断、双语 Web 与原生 macOS 桌面操控放进同一开源可复现基准，但抽象 GUI 接口、语种非对称与裁判依赖仍构成主要边界。

- **边界与混杂**：主评测依赖无障碍树元素级 GUI 动作而非原始像素坐标定位，在视觉密集或无障碍树缺失的应用界面上可能高估实际操作能力；口语回答与人工辅助环节由单一 `GPT-6.1-Terra` 裁判评分，存在一定模型偏好混杂；中文样本仅覆盖 Web 421 题且仅 5 套系统支持评测，同时未包含中文 macOS 子集；第 5 节 `Skydive` 仅跑了 589/695 子集且接口不同，无法与主表直接对齐。
- **未覆盖缺口与下一步**：基准尚未涵盖纯视觉像素级语音代理、带背景音乐/多说话人重叠的真实嘈杂声学环境、语音克隆安全越权以及长时间跨应用持续对话；下一步控制应并行增加原始截图像素动作轨道、补齐中文 macOS 评测集，并在全量 695 项英文题上统一评测原生多模态计算机使用系统。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.32416v2](https://arxiv.org/html/2612.32416v2) · [Project page](https://lab.cybopal.com/full-duplex-cua-bench) · [Official GitHub](https://github.com/cybopal/full-duplex-cua-bench) · [HuggingFace Dataset](https://huggingface.co/datasets/cybopal/full-duplex-cua-bench)
