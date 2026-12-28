# QuickGameBench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-23` · [原始来源](https://arxiv.org/html/2612.40075v1)<br>
> **GPT-6.1 Terra · openai-skydive — Mean Score (0–1): 0.605** (18 套 AI 最高（31/60 通关，95% CI [0.56, 0.64]，同权重 Codex SDK 仅 0.018）)；**Qwen4-35B-A3B (FP8) · local-inference — Mean Score (0–1): 0.126** (非实时视频脚手架最高（4/60 通关，0.21 s 延迟，$0.66/轮）)；**GPT-6.3 Astra · codex-agent-sdk — Mean Score (0–1): 0.105** (回合制远程 API 最高（3/60 通关，2.82 s 延迟；Claude Opus 5.5 0.064）)<br>
> <sub>表 2 与附表 B1：QuickGameBench 全部 20 款不可暂停实时 HTML5 游戏（每套系统 3 次测试共 60 局），归一化得分均值 (0–1)；人类 5 人面板均值 0.793（72/100 通关）。<em>实时视频流脚手架（openai-skydive）与回合制 API/本地推理循环差异高达 34 倍，属端到端感知-动作闭环系统对比，且 Skydive 未披露延迟与美元成本。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](quickgamebench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-gui) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/quickgamebench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Computer-Use & GUI Agents · 🔭 前沿 (Frontier) · `2026-12-23` |
| **核心考察** | 不可暂停实时视觉计算机控制基准，包含 20 款原创 30–60 秒确定性 HTML5 浏览器游戏（24 fps 原始 768×768 像素输入、异步键鼠输出），揭示同款 GPT-6.1 Terra 在实时视频循环 Skydive（0.605）与回合制 Codex SDK（0.018）间存在 34 倍脚手架鸿沟（人类 5 人面板 0.793）。 |
| **评测维度** | `网页交互执行` · `视觉定位与元素识别` · `动态界面与安全鲁棒` · `长程多步界面规划` · `网页与实时搜索` · `多模态与 GUI` · `执行成功` · `效率与成本` · `确定性指标` · `可执行验证` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.40075v1) · [💻 代码](https://github.com/gstar-2026-team-project/QuickGameBench) · [🌐 项目](https://quickgamebench.com) · [📊 结构化结果 JSON](../data/results/quickgamebench.json) · [📚 引用 0](https://openalex.org/W7254366442) |
| **相关评测** | [Online-Mind2Web](online-mind2web.md) · [DeepWork](deepwork.md) · [DuplexGUI](duplexgui.md) · [OSWorld 2.0](osworld-2.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/quickgamebench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/quickgamebench-light.svg" />
  <img alt="QuickGameBench 主轨道成绩对比图（Mean Normalized Score (0–1)）" src="../assets/charts/quickgamebench-light.svg" width="100%" />
</picture>

<sub>Mean Normalized Score (0–1) · 18 条已记录结果 · 15 个骨干模型 · 已记录最佳：0.605（openai-skydive (Live-video) / GPT-6.1 Terra） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/quickgamebench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部正文（Introduction、Benchmark Design、20 Games & Scoring、Evaluation Setup、Results 表 2 与延迟-能力分析、Discussion & Limitations）及附录 B（完整 21 行主表 B1 与 20 题逐项矩阵表 B2），并核验官网排行榜 quickgamebench.com 与官方 GitHub 代码库在线可访问；未独立复现实验。

[arXiv:2612.40075v1](https://arxiv.org/html/2612.40075v1) · [Official Leaderboard](https://quickgamebench.com) · [Official GitHub](https://github.com/gstar-2026-team-project/QuickGameBench)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

QuickGameBench 以**不可暂停实时视觉计算机控制与低延迟感知-动作闭环能力**为测量对象，正面回应传统计算机使用基准“环境在模型思考时完全静止等待”的失真前提，检验代理能否在每秒 24 帧持续演化的动态画面中实时观察、推理并异步发出精确键鼠动作。

- **20 款原创 30–60 秒确定性 HTML5 游戏**：所有 20 款游戏均为从零原创（防预训练记忆污染），涵盖躲避、接球、瞄准、记忆追踪、实时拖拽与连续微操等多样机制。每局限定 **30–60 秒**、**严禁暂停**、界面**不显示数值分数**（倒逼纯视觉进度感知），智能体仅接收原始 **768×768 RGB 视频帧**并输出异步键盘/鼠标事件。全集采用 Harbor 容器与浏览器 Exam Mode 封装，确定性状态机给出陡峭部分分（归一化至 `[0, 1]`，仅完整通关得 1.0），且每款游戏均配有 1.000 分的确定性脚本 Oracle 与 0.000 分的无动作基线。
- **相比既有基准**：相比静止等待模型回复的 [OSWorld 2.0](osworld-2.md)、[AgenticVBench Pro](agenticvbench-pro.md) 与 [ScreenSpot-Pro](screenspot-pro.md)，或聚焦语音打断的 [DuplexGUI](duplexgui.md)，QuickGameBench 首次把物理实时时钟与低延迟连续视觉操控作为第一性瓶颈，并配齐 5 人盲测人类面板（均值 0.793、72/100 通关，覆盖全部 20 题逐局数据）以锚定清晰的人机能力上限。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

QuickGameBench 在同一 20 题 Harbor/浏览器实时评测协议下对比 **6 大求解器家族共 18 套 AI 系统**，并显式记录请求延迟与美元成本，构建兼顾准确率、速度与架构差异的公平比较框架。

- **六大脚手架家族与三次独立试跑**：18 套系统横跨 `openai-skydive`（实时视频流桌面代理）、`local-inference`（本地 GPU 快速 VLM，如 `Qwen4-35B-A3B FP8`、`Inkling 2 Mini`、`Nemotron 3 Nano Omni`、`Qwen3.5-9B/0.8B`）、`codex-agent-sdk`（`GPT-6.3 Astra`、`GPT-6.2 Sol`、`GPT-6.1 Terra`、`GPT-6 Luna`）、`claude-agent-sdk`（`Claude Opus 5.5`、`Fable 5.2`、`Sonnet 5.5`、`Haiku 5.5`）、`decisions`（`mammoth-1`、`GPT-6 Luna`、`Jev 1.14.0`）以及 `openai-realtime`（`GPT-realtime-2.1-mini`）。每套 AI 系统每款游戏跑 **3 局共 60 局**，报告均值与 95% 置信区间、通关局数、单次请求平均延迟（秒）以及单轮 20 局预估成本（USD）。
- **同权重跨脚手架对照设计**：实验刻意将同一模型权重放入不同循环（`GPT-6.1 Terra` 同时跑 `openai-skydive` 与 `codex-agent-sdk`；`GPT-6 Luna` 同时跑 `openai-decisions` 与 `codex-agent-sdk`），从而将“骨干智力”与“感知-动作循环延迟”直接解耦。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表 B1：QuickGameBench 全部 20 款不可暂停实时 HTML5 游戏（每套 AI 系统 3 次独立测试共 60 局，768×768 原始 RGB 画面、24 fps、无分数显示、陡峭部分分 [0, 1]；人类 5 人面板 100 局），同步报告归一化得分均值（0–1）、通关局数、单次请求平均延迟（秒）与单轮 20 局预估美元成本。

| 模型 / 系统 | Mean Score (0-1) | Cleared | Latency (s) | Cost (USD) |
|---|---|---|---|---|
| Human panel (n=5) | 0.793 | 72/100 | – | – |
| GPT-6.1 Terra (openai-skydive) | 0.605 | 31/60 | – | – |
| Qwen4-35B-A3B (FP8, local-inference) | 0.126 | 4/60 | 0.21 | 0.66 |
| GPT-6.3 Astra (codex-agent-sdk) | 0.105 | 3/60 | 2.82 | 1.96 |
| Inkling 2 Mini (local-inference) | 0.089 | 3/60 | 0.21 | 1.12 |
| Claude Opus 5.5 (claude-agent-sdk) | 0.064 | 1/60 | 2.31 | 2.17 |
| mammoth-1 (local-decisions) | 0.038 | 1/60 | 0.31 | 0.37 |
| Claude Fable 5.2 (claude-agent-sdk) | 0.033 | 0/60 | 3.19 | 4.65 |
| GPT-6.2 Sol (codex-agent-sdk) | 0.033 | 0/60 | 2.39 | 0.68 |
| GPT-6 Luna (openai-decisions) | 0.021 | 0/60 | 0.54 | 0.20 |
| GPT-6.1 Terra (codex-agent-sdk) | 0.018 | 0/60 | 2.71 | 0.31 |
| GPT-realtime-2.1-mini (openai-realtime) | 0.015 | 0/60 | 1.55 | 0.46 |

表 2 与附表 B1 揭示出实时控制领域极具颠覆性的“脚手架与延迟主导律”：
- **实时视频循环领跑但仍落后人类面板**：`openai-skydive`（`GPT-6.1 Terra`）以 **0.605**（95% CI [0.56, 0.64]，31/60 通关，9 款游戏三次全通）断层领先全部 AI 系统，但仍显著低于 5 人人类面板的 **0.793**（[0.74, 0.85]，72/100 通关，个人区间 0.593–0.913），并在多款连续微操游戏（如 Paddle Bounce 0.02、Orchard Slash 0.03）几乎归零。
- **同权重 34 倍鸿沟证明回合制循环失灵**：完全相同的 `GPT-6.1 Terra` 权重从实时视频 `openai-skydive`（**0.605**）换到回合制 `codex-agent-sdk`（2.71 s 延迟）后暴跌 **34 倍至 0.018**（0/60 通关）；全部 17 套非实时视频 API/本地脚手架得分均被死死压在 **0.002–0.126** 区间，其中 12 套实现 **0/60 零通关**。
- **低延迟本地开源 VLM 反超慢速远程旗舰**：单次请求仅 **0.21 s** 的本地 `Qwen4-35B-A3B (FP8)` 以 **0.126**（4/60 通关，$0.66）击败 2.82 s 延迟的远程旗舰 `GPT-6.3 Astra`（**0.105**，3/60，$1.96）与 2.31 s 的 `Claude Opus 5.5`（**0.064**，1/60，$2.17），`Inkling 2 Mini`（0.21 s，**0.089**，3/60）同样超过全部 Claude 5.5/5.2 回合制配置。

[arXiv:2612.40075v1](https://arxiv.org/html/2612.40075v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

QuickGameBench 用 20 款原创不可暂停游戏一针见血地暴露出当前回合制电脑代理的实时控制盲区，但游戏域抽象、硬件网络混杂与 Skydive 指标缺失界定了其结论边界。

- **边界与混杂**：榜首差异极大程度上由“脚手架控制循环与端到端延迟”而非纯粹模型权重决定（远程 API 受网络往返与推理延迟双重惩罚，而本地 FP8 VLM 享有 0.21 s 物理优势）；榜首 `openai-skydive` 作为专有实时视频桌面产品未公开每步延迟、帧率与美元成本，难以作帕累托效率对比；20 款 30–60 秒 2D 街机小游戏虽然纯净无污染，却不含文字读写、多窗口办公语义或长时规划。
- **未覆盖缺口与下一步**：基准尚未覆盖需要实时视觉微操的真实生产力软件（如视频时间轴拖拽、矢量绘图、实时仪表盘告警响应）、音频提示线索以及跨多局在线学习适应；下一步控制应要求所有实时视频代理披露有效控制频率与算力成本，并将不可暂停协议扩展至实时桌面/网页生产力交互任务。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.40075v1](https://arxiv.org/html/2612.40075v1) · [Official Leaderboard](https://quickgamebench.com) · [Official GitHub](https://github.com/gstar-2026-team-project/QuickGameBench)
