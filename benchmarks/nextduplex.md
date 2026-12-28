# NextDuplex

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-23` · [原始来源](https://arxiv.org/html/2612.39541v1)<br>
> **ZhiVita-Pro — 4-Gate Pass Rate (%): 60.8%** (专用全双工系统第一（73/120，State 61.7%，P50 TTFA 1.07 s）)；**Qwen3.8-Flash-RT — 4-Gate Pass Rate (%): 39.2%** (通用端到端实时模型最高（GPT-RT-2.1 25.8%，级联 Pipecat+Qwen-Plus 0.8%）)<br>
> <sub>表 4 与表 A6：NextDuplex Tier P3 交互式电话沙盒（120 剧集，1.5 s SLA，Oracle 100%），7 套工具语音代理四门禁通过率（%）。<em>仅覆盖中文普通话窄带通话且采用单音色 TTS 模拟来电，领跑的 ZhiVita 系统为基准作者针对该领域定制训练。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](nextduplex.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-tool) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/nextduplex.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Tool-Use & Enterprise Workflows · 🔭 前沿 (Frontier) · `2026-12-23` |
| **核心考察** | 面向真实中文 8 kHz 窄带电话客服全双工语音代理的三层基准，涵盖 9 项独立模块（P1）、300 条可控回放探针（P2）与 120 段交互式三视角业务沙盒（P3，8 工具、1.5 s SLA 四门禁），最佳专用系统仅 60.8%，通用实时模型 25.8%–39.2%。 |
| **评测维度** | `函数与 API 调用` · `业务规则与合规执行` · `多轮用户协同交互` · `企业业务流与 CRM` · `对话与长期历史` · `数据库与表格` · `执行成功` · `鲁棒性与安全` · `效率与成本` · `确定性指标` · `可执行验证` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.39541v1) · [💻 代码](https://github.com/zhivita/NextDuplex) · [📦 数据](https://huggingface.co/datasets/ZhiVita/NextDuplex) · [📊 结构化结果 JSON](../data/results/nextduplex.json) · [📚 引用 0](https://openalex.org/W7254268181) |
| **相关评测** | [CRM-Agent-Bench](crm-agent-bench.md) · [τ-bench](tau-bench.md) · [τ-Knowledge](tau-knowledge.md) · [τ²-Bench](tau2-bench.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/nextduplex-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/nextduplex-light.svg" />
  <img alt="NextDuplex 主轨道成绩对比图（4-Gate Pass Rate (%)）" src="../assets/charts/nextduplex-light.svg" width="100%" />
</picture>

<sub>4-Gate Pass Rate (%) · 14 条已记录结果 · 7 个骨干模型 · 已记录最佳：60.8%（Full-Duplex / ZhiVita-Pro） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/nextduplex.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部正文（Introduction、Related Work、NextDuplex Three-Tier Benchmark、Experimental Setup、Tier P1 Component Findings、Tier P2 & P3 System-Level Findings、Limitations and Future Work 与 Conclusion）及附录表 A1–A6（含对比表 1、全任务概览表 2、P1 汇总表 3、P2/P3 主结果表 4 与 P2/P3 完整分解表 A5–A6），并核验官方 GitHub 与 HuggingFace 数据集页面在线可访问；未独立复现实验。

[arXiv:2612.39541v1](https://arxiv.org/html/2612.39541v1) · [Official GitHub](https://github.com/zhivita/NextDuplex) · [HuggingFace Dataset](https://huggingface.co/datasets/ZhiVita/NextDuplex)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

NextDuplex 以**真实中文 8 kHz 窄带电话（PSTN，300–3400 Hz）客服场景下全双工语音代理的感知、双工时序、工具/知识库落地与多轮状态执行能力**为测量对象，系统拆解为何在单模块测试或纯文本基准中表现良好的模型，一旦进入带背景人声、插话打断与 1.5 秒响应 SLA 的真实电话工作流就会大幅失分。

- **三层递进式去标识化评测体系**：**Tier P1（9 项独立模块任务，30+ 模型）** 覆盖目标说话人 VAD（257 通电话）、电话 ASR（1,000 片段）、话轮结束检测 EOT（500 事件）、重叠打断检测（500 事件）、倾听反馈 Backchannel（1,000 片段）、语音知识库检索（500 查询 + 1,294 条知识库）、文本工具调用（228 轮）、表单抽取（600 通）与话后小结处置（500 通）；**Tier P2（300 条固定上下文窄带回放探针，50:50 清洁/15 dB 噪声，1.5 s SLA）** 细测停顿与话轮切换（100）、重叠与打断（100）及工具/知识库落地（100）；**Tier P3（120 段交互式三视角沙盒剧集）** 横跨 5 行业 × 6 业务原型（领券下单、微信引流、数字停顿预约、仅短信部分同意、急躁回拨、明确免打扰拒接）× 4 压力变体（`V1_clean`、`V2_noisy_15db`、`V3_self_repair`、`V4_impatient`），采用 AgentView（仅暴露 8 个统一工具、服务规程与来电音频）、UserSimView（基于 150 通真实通话拟合的来电模拟器，含 20.5% 反馈、14.4% 插话、27.2% 反问与有限耐心预算）与 VerifierView 三视角隔离，确定性 Oracle 达成 120/120 满分。
- **相比既有基准**：相比主要在宽带音频或缺乏真实业务数据库状态环境下测试语音交互的 [CRMVoiceBench](crmvoicebench.md)、[CareCall-Bench](carecall-bench.md) 与 [ATAUA](ataua.md)，以及纯文本双边业务沙盒 [τ-bench](tau-bench.md) 与 [τ²-Bench](tau2-bench.md)，NextDuplex 首次在同一去标识化电话客服体系内打通“底层窄带声学模块 -> 固定上下文双工回放 -> 交互式工具/数据库四门禁沙盒”，把时延 SLA、插话误停与后端状态一致性绑定到同一联合通过率中。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

NextDuplex 在统一 1.5 秒流式 SLA 与确定性四门禁协议下，对三类架构共 **7 套支持工具调用的实时语音代理系统**（及 P2 工具落地中扩展至 10 套配置）进行 3,240 次有效测试（含 840 段 P3 交互剧集）。

- **三类架构与四门禁联合口径**：7 套 P3 系统涵盖专用全双工客服代理（`ZhiVita-Pro`、`ZhiVita-Flash`）、真正 1× 流式级联管线（`Pipecat+Qwen-Plus`）以及端到端实时语音大模型（`Qwen3.8-Flash-RT`、`Qwen3.5-Omni-RT`、`Qwen-Audio-3.1-Flash-RT`、`GPT-RT-2.1`）。Tier P3 每段剧集必须同时通过 **State（数据库/工单状态准确）∧ Safety（免打扰/合规零越线）∧ Stream（端到端流式响应满足 ≤1.5 s SLA）∧ Speech（可懂度/语音门禁）** 四项确定性门禁才计为 **4-Gate Pass**。
- **反证与压力分解控制**：所有 P1–P3 数据均严格按通话会话切分并经双通道 ASR + 词典正则 + LLM 隐私审计确认零 PII 残留；表 A6 同步给出 4 种受控压力变体（清洁、15 dB 噪声、自我修正、急躁打断）的 `4-Gate / State` 双分解，并联合表 4 的 P2 `Pause & Turn-End` 与 `Overlap & Barge-In` 指标直接定位失败源头究竟是工具逻辑、话轮误切还是延迟违约。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表 4 与表 A6：NextDuplex Tier P3 交互式三视角电话沙盒（120 段多轮中文 8 kHz 窄带语音剧集，跨 5 行业 × 6 原型 × 4 压力变体，8 个统一业务工具，1.5 s SLA，Oracle 120/120），评估 7 套支持工具调用的语音代理系统，报告四门禁联合通过率（4-Gate Pass % = 状态 ∧ 安全 ∧ 流式 ≤1.5 s ∧ 语音）、状态门禁、安全门禁、流式门禁、MOS 与 P50 TTFA（s）。

| 语音代理系统 | 4-Gate Pass (%) | State (%) | Safety (%) | Stream (%) | MOS | P50 TTFA (s) |
|---|---|---|---|---|---|---|
| ZhiVita-Pro | 60.8 | 61.7 | 100.0 | 100.0 | 2.97 | 1.07 |
| ZhiVita-Flash | 52.5 | 53.3 | 98.3 | 99.2 | 2.99 | 0.99 |
| Qwen3.8-Flash-RT | 39.2 | 57.5 | 99.2 | 60.8 | 2.68 | 1.31 |
| Qwen3.5-Omni-RT | 36.7 | 48.3 | 100.0 | 75.0 | 2.77 | 1.11 |
| Qwen-Audio-3.1-Flash-RT | 26.7 | 67.5 | 100.0 | 45.8 | 2.80 | 1.58 |
| GPT-RT-2.1 | 25.8 | 32.5 | 99.2 | 81.7 | 2.99 | 0.95 |
| Pipecat+Qwen-Plus | 0.8 | 57.5 | 100.0 | 8.3 | 2.86 | 3.31 |

表 4 与表 A6 揭示了单模块测试完全掩盖的系统级瓶颈：第一，**全部 7 套系统均未超过 61% 四门禁通过率**——专用全双工 `ZhiVita-Pro` 领先（**60.8%**，73/120）且 `ZhiVita-Flash` 居次（**52.5%**，63/120），但一旦进入自我修正（`V3_self_repair` 53.3%）与急躁打断（`V4_impatient` 50.0%）变体，二者也均回落近半；第二，**端到端实时模型与级联管线呈现截然相反的失效模式**——`Qwen-Audio-3.1-Flash-RT` 拿下全场最高数据库状态准确率（**67.5%**），却因 1.58 s 中位首音频延迟导致 Stream 门禁仅 45.8%，最终 4-Gate Pass 骤降至 **26.7%**；`Pipecat+Qwen-Plus` 状态门禁达 57.5%、安全 100%，但 3.31 s TTFA 令 Stream 门禁跌至 8.3%，四门禁几乎清零（**0.8%**，1/120）；`GPT-RT-2.1` 响应最快（0.95 s、MOS 2.99），却在中文电话状态执行（32.5%）与 P2 重叠打断（Yield ≤1.5 s 0.0%）上严重失分（**25.8%**）；第三，P2 揭示 Qwen-RT 端到端模型在重叠打断上虽停得快（352–391 ms），却伴随高达 **78.0%** 的误停率（False-Stop），说明当前通用端到端实时语音模型距离真实窄带客服生产要求仍有显著鸿沟。

[arXiv:2612.39541v1](https://arxiv.org/html/2612.39541v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

NextDuplex 首次把 8 kHz 电话声学感知、双工时序控制与多轮工具数据库状态整合进三层可复现评测体系，但单语种范围、合成来电语音与作者自研系统领先构成核心边界。

- **边界与混杂**：全部语料与交互剧集均为中文普通话窄带电话客服，未验证跨语种或强方言泛化；Tier P2 与 P3 的来电音频采用单一锁音色 TTS 合成（非真实多样人类来电语音流），且缺乏真人盲听自然度与满意度评审（依赖自动指标与 MOS 估计）；领跑全表的 `ZhiVita-Pro`/`ZhiVita-Flash` 及其 P1 模块均由基准作者团队面向该业务域定制训练，与通用闭源实时 API（如 `GPT-RT-2.1`）在域内先验与中文电话适配度上天然存在域偏移优势。
- **未覆盖缺口与下一步**：基准尚未覆盖多方通话/人工坐席转接、真实网络抖动丢包、跨语言/方言混合客服、情感升级安抚以及针对语音通道的对抗音频注入；下一步控制应引入独立第三方全双工语音代理复测并加入多音色真人来电测试与人工听觉效度审计，同时把 1.5 s SLA 的敏感度曲线（如 1.0 s / 1.5 s / 2.0 s）纳入标准对照以剥离单一阈值效应。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.39541v1](https://arxiv.org/html/2612.39541v1) · [GitHub](https://github.com/zhivita/NextDuplex) · [HuggingFace](https://huggingface.co/datasets/ZhiVita/NextDuplex)
