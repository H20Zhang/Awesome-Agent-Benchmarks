# AICC Bench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-18` · [原始来源](https://arxiv.org/html/2612.30293v1)<br>
> **Realtime1-Mini (Full-duplex) — Web 5 s Spoken Accuracy (%): 35.9%** (5 套系统最高（Web Full 60.1%，Calls 43.2%；Docs 5 秒仅 14.0%、Full 68.4%）)；**AmphionLive-4B (Full-duplex) — Web 5 s Spoken Accuracy (%): 18.4%** (5 秒次席（Source F1 仅 2.2%），反超首语音最快、Source F1 68.1% 的 MoshiRAG（6.5%）)<br>
> <sub>表3：AICC Bench 732 通 Web 保留固定调度通话（1,360 题、979,110 段落 BM25 索引，2×H100 实时流式回放），5 秒及时口语准确率（%）。<em>来电语音为清晰英文合成 TTS 且按固定脚本不随回复自适应；评分依赖 Whisper 转录后 LLM 判定。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](aicc-bench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-rag) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/aicc-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | RAG / Agentic Retrieval · 🔭 前沿 (Frontier) · `2026-12-18` |
| **核心考察** | 全双工流式语音 RAG 基准（1,092 通双声道英文通话、4.81 小时、1,910 题，覆盖 97.9 万 Web 与 2.5 万软件 Docs 段落），联合评测历史条件检索触发、证据送达与 5 秒/10 秒/Cut/Full 及时口语准确率（Web 5 秒最高 35.9%、Docs 仅 14.0%）。 |
| **评测维度** | `迭代式搜索` · `实时与变化语料` · `多模态检索` · `可靠性与鲁棒性` · `对话与长期历史` · `文档与语料库` · `网页与实时搜索` · `回答质量` · `检索质量` · `效率与成本` · `确定性指标` · `LLM Judge` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.30293v1) · [📦 数据](https://huggingface.co/datasets/Scicom-intl/Synthetic-Stereo-Calls) · [🌐 项目](https://sunggukcha.github.io/aicc-bench/) · [📊 结构化结果 JSON](../data/results/aicc-bench.json) · [📚 引用 0](https://openalex.org/W7253787053) |
| **相关评测** | [MERRIN](merrin.md) · [EvidenceAgentBench](evidenceagentbench.md) · [StreamDR](streamdr.md) · [InSite-Bench](insite-bench.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/aicc-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/aicc-bench-light.svg" />
  <img alt="AICC Bench 主轨道成绩对比图（Web 5 s Spoken Accuracy (%)）" src="../assets/charts/aicc-bench-light.svg" width="100%" />
</picture>

<sub>Web 5 s Spoken Accuracy (%) · 20 条已记录结果 · 2 个骨干模型 · 已记录最佳：35.9%（Realtime1-Mini (+ Qwen4-35B-A3B FP8 reader) / Realtime1-Mini） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/aicc-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部 7 节正文（含通话语料统计表 1、保留集 Fixed 调度 BM25 主结果表 3、行为诊断表 4、检索后信息流失分析第 6.1 节、时间截止曲线图 1、Fixed vs Wait 配对调度表 11 及第 7 节结论与 AI 披露声明），并核验官方项目页与 HuggingFace Synthetic-Stereo-Calls 数据集在线可访问；未独立复现实验。

[arXiv:2612.30293v1](https://arxiv.org/html/2612.30293v1) · [Project page](https://sunggukcha.github.io/aicc-bench/) · [HuggingFace Dataset](https://huggingface.co/datasets/Scicom-intl/Synthetic-Stereo-Calls)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

AICC Bench 的核心测量对象是**全双工实时语音助手在真实对话流中“何时检索、能否检中、以及能否在截止时间内把正确证据说给来电者听”的端到端流式检索与交付能力**。

- **双集合固定来电者双声道通话集**：全集包含 **1,092 通剧本化英文双声道语音通话**（总来电语音 4.81 小时、5,622 轮来电发言、1,910 道知识问答与 3,712 轮无需检索的寒暄/停顿/闲聊，外加 9,240 通隔离训练通话，表 1），分为两个互补测试集：**Web 集**（892 通、732 通保留测试含 1,360 题，基于 MS MARCO 构造，674 题追问可直接复用前文已检索段落，共享 979,110 段落 BM25 索引）测试历史复用与避免冗余检索；**Docs 集**（200 通全保留含 250 题、124 题需多事实，覆盖 Kubernetes、PostgreSQL、CloudNativePG、CPython、Apache Spark 与 Terraform AWS 六大软件版本文档并混入 5,262 条干扰段落，共享 25,251 段落 BM25 索引）测试难以靠参数记忆蒙对的版本细节。每通电话 3–8 轮来电录音由 `Qwen3-TTS` 合成 24 kHz 音频，追问不预设特定回复，使完全一致的音频流可严格跨系统重放。
- **全链路事件日志与多截止点及时性评分**：系统按 20 ms 帧流式运行并同步记录双声道音频、检索请求、结果返回时间与逐词对齐。评测拆解三环：（1）基于对话历史条件化的检索触发（`Source F1`、`Reference F1` 与非问题误触发率 `FP`）；（2）语音结束前所需证据是否送达（`Hit`）；（3）在不同时间截止窗口（问题结束后 **5 s**、**10 s**、下一轮来电开始前 **Cut**、回复末尾 **Full**、追问 **Later** 与整通电话全部答对 **Calls**）已播报内容是否完整正确。
- **相比既有基准**：相比离线文本多轮检索 [MTRAG-UN](mtrag-un.md)、静态多模态搜索 [MERRIN](merrin.md) 或实时视频流深度研究 [StreamDR](streamdr.md) 与 [LiveDRBench](livedrbench.md)，AICC Bench 首次将全双工语音打断、异步外部检索决策、首字延迟与 5 秒/10 秒/Cut/Full 多截止点准确率统一到可精确重放的双声道通话协议中，直接证明“仅改变时间截止点就会在同一批录音上反转系统排名”。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

AICC Bench 在同一硬件、同一 BM25 索引与同一时间调度下直接对比全双工原生语音 RAG 助手与流式级联管线，并用配对对照定位各环节损耗。

- **五套受测系统与统一阅读器/索引控制**：全部五套系统在 932 通保留通话（732 Web + 200 Docs，共 4,660 次重放、8,050 道排程问答）上各占 2 张 H100 GPU 实时运行，查询完全相同的 BM25 索引（最多返回 5 条，表 3）。三套全双工助手（`MoshiRAG`、`AmphionLive-4B`、`Realtime1-Mini`）统一共享 `Qwen4-35B-A3B`（FP8）作为外部检索阅读器；两套流式级联基线（`Qwen3.8-27B` 与 `Qwen4-35B-A3B`）统一使用 `MiMo-V2.5-ASR` 转录与 `Qwen3-TTS` 8 帧起播合成，来电语音会打断未播完输出。
- **转录、双裁判与 Fixed vs. Wait 调度对照**：助手语音经 `Whisper large-v3-turbo` 转录后由 `DeepSeek-V4.1-Flash` 依据必含事实与引用键判定正确性，并由 `Qwen4-35B-A3B` 交叉核验（132 道配对 Docs 题上双裁判仅差 2 题：113 vs 43 对 115 vs 43，第 6.1 节）。表 11 进一步对比实时打断调度（`Fixed`）与等待播完调度（`Wait`）及无检索语音模型（`Moshika`、`Moshiko`、`GLM-4-Voice-of-Reason-9B`、`MiniCPM-o-4.5`、`Step-Audio-2-mini`），量化实时节奏下流式缓冲与检索延迟的真实代价。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表3（Web 保留集）：AICC Bench 全部 732 通保留固定调度（Fixed）英文双声道语音通话（共 1,360 道知识问答，共享 979,110 段落 BM25 索引，双 H100 GPU 实时 20 ms 帧流式回放，Whisper large-v3-turbo 转录并由 DeepSeek-V4.1-Flash 评分、Qwen4-35B-A3B 交叉复核）；报告检索决策 Source F1（%）、证据命中率 Hit（%）、首语音延迟 Start（秒）及 5 秒、10 秒、Cut、Full 与整通电话 Calls 正确率（%）。

| 系统 | Source F1 (%) | Hit (%) | Start (s) | 5 s (%) | 10 s (%) | Cut (%) | Full (%) | Calls (%) |
|---|---|---|---|---|---|---|---|---|
| Realtime1-Mini | 45.1 | 31.1 | 1.18 | 35.9 | 58.0 | 58.9 | 60.1 | 43.2 |
| AmphionLive-4B | 2.2 | 1.9 | 1.56 | 18.4 | 25.7 | 25.9 | 27.0 | 15.4 |
| Qwen3.8-27B (cascade) | 57.7 | 43.0 | 2.11 | 14.3 | 37.2 | 38.7 | 39.9 | 26.1 |
| Qwen4-35B-A3B (cascade) | 57.2 | 36.0 | 1.72 | 7.0 | 20.2 | 20.6 | 21.5 | 12.0 |
| MoshiRAG | 68.1 | 41.1 | 0.64 | 6.5 | 22.4 | 21.9 | 25.5 | 14.2 |

表 3 与图 1 暴露了全双工语音 RAG 极其严峻的实时前沿与排名反转现象。第一，**5 秒及时交付准确率全部低于 36%**：在 Web 保留集上，综合最强的 `Realtime1-Mini` 在回复末尾（Full）达 60.1%、整通电话全对（Calls）仅 43.2%，而在 5 秒截止点仅达 **35.9%**；在更依赖版本证据的 Docs 保留集（200 通 / 250 题）上，`Realtime1-Mini` 虽在 Full 达 68.4%（Calls 63.0%），5 秒准确率却骤降至 **14.0%**，其余四套系统 5 秒仅 **0.4%–5.6%**（Full 仅 4.4%–20.4%）。第二，**首字快和高检索 F1 都不等于及时说对**：`MoshiRAG` 拥有最快首语音延迟（Web 0.64 s、Docs 0.46 s）与最高 Web Source F1（68.1%），但在 5 秒截止点仅 6.5%（反被几乎不检索的 `AmphionLive-4B` 以 18.4% 领先 11.9 个百分点！）。第 6.1 节的配对剖析揭示根源在**检索后口语转述流失**：在 132 道 `Realtime1-Mini` 与 `MoshiRAG` 同样拿到正确阅读器参考答案的 Docs 题上，前者说对 113 题而后者仅说对 43 题（相差 53.0 个百分点），且流失在 `MoshiRAG` 生成文本阶段已出现（160 题中仅 52 题文本通过、46 题口语通过）。第三，表 11 证实固定节奏下级联系统（`Qwen3.8-27B` 缓冲模式在 Wait 下 Web 68.2%、Docs 54.0%，但在 Fixed 下骤降至 14.7% 与 2.0%）极易因等待检索与 TTS 缓冲而被来电打断。

[arXiv:2612.30293v1](https://arxiv.org/html/2612.30293v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

AICC Bench 将 RAG 评测从静态文本推进至 20 ms 帧级全双工语音交互与时间截止曲线，但合成音频、脚本化非自适应来电者与自动转录链仍限制了外推范围。

- **边界与混杂**：全部来电音频均为英文 `Qwen3-TTS` 合成清晰语音，且来电者按固定剧本发声而不会根据助手回复动态追问或重述，因此结果不能直接外推至多语种、嘈杂电话信道或自适应真实客户；所有问答脚本、答案键与初审均有前沿 LLM（`DeepSeek-V4.1-Flash`、`GPT-6 Luna`、`GPT-6.1 Terra`）参与；口语评分依赖 `Whisper large-v3-turbo` 自动转录再交 LLM 裁判，语音识别错误会向评分传播；此外作者指出更难的检索索引会在不改变模型任何决策的情况下人为抬高 `Search F1`（如 `MoshiRAG` 上升 13.0 个百分点），因此不能孤立解读 F1。
- **未覆盖缺口与下一步**：当前评测仅在 BM25 主索引（表 11 仅对级联补充稠密检索）与本地开源系统上运行，尚未纳入闭源商用全双工语音 API、自适应真人/仿真交互来电者、多语种声学噪声与打断礼仪/自然度人工评测；下一步控制应在相同 20 ms 双声道框架下引入自适应对话来电者、真实电话声学退化及跨稠密/混合检索器与商用实时语音代理的受控对比。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.30293v1](https://arxiv.org/html/2612.30293v1) · [Project page](https://sunggukcha.github.io/aicc-bench/) · [HuggingFace Dataset](https://huggingface.co/datasets/Scicom-intl/Synthetic-Stereo-Calls)
