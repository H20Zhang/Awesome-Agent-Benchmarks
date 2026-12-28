# RepoDiet

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-23` · [原始来源](https://arxiv.org/html/2612.39207v1)<br>
> **Claude Code · Claude Opus 5.5 — Mean Gated F1 (0–1): 0.494** (5 款智能体最高（Recall 0.790，Precision 0.462，Gate 0.933）)；**Claude Code · Claude Haiku 5.5 — Mean Gated F1 (0–1): 0.455** (第二名（三轮均值 0.451；Vulture 静态基线仅 0.167）)<br>
> <sub>表2：164 项 Python 代码清理任务（128 仓库、1,635 必删单元，测试+契约安全门控），首轮 Mean gated F1 (0–1)。<em>仅涵盖 Python 仓库、Opus 仅测 1 轮且未评测 GPT-6/Gemini 4 系列，参考提交可能遗漏部分合法额外死代码。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](repodiet.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-coding) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/repodiet.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Coding & SWE Agents · 🔭 前沿 (Frontier) · `2026-12-23` |
| **核心考察** | NUS 与北大提出的代码安全删减与仓库瘦身基准：128 个 Python 仓库的 164 项历史清理任务（1,635 个必删单元，覆盖兼容代码、过期弃用与内部死代码），经测试与受保护契约门控 F1 评分；Claude Opus 5.5 以 0.494 居首，非测试门控截获了 38.1% 被单元测试放行的破坏性删除。 |
| **评测维度** | `仓库级工程与特性` · `调试与缺陷修复` · `测试生成与验证` · `代码与研究仓库` · `回答质量` · `执行成功` · `鲁棒性与安全` · `确定性指标` · `可执行验证` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.39207v1) · [📊 结构化结果 JSON](../data/results/repodiet.json) · [📚 引用 0](https://openalex.org/W7254292857) |
| **相关评测** | [CyberPlayground](cyberplayground.md) · [MedSWE-Bench](medswe-bench.md) · [SciProgramBench](sciprogrambench.md) · [GoodCodeBench](goodcodebench.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/repodiet-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/repodiet-light.svg" />
  <img alt="RepoDiet 主轨道成绩对比图（Mean Gated F1 (0–1)）" src="../assets/charts/repodiet-light.svg" width="100%" />
</picture>

<sub>Mean Gated F1 (0–1) · 5 条已记录结果 · 5 个骨干模型 · 已记录最佳：0.494 F1（Claude Code / Claude Opus 5.5） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/repodiet.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 证据阅读状态

- 状态：`full-text-reviewed`（2026-12-28）
- 说明：已阅读原文全部正文（Introduction、Benchmark Design & Evidence Classes、Safety-Gated F1 Scoring、Experiments、Precision-Recall & Multi-Round Stability Analysis、Beyond-Reference Audits、Limitations）及附录全部表格（表 1–20，含三类清理证据表 1、首轮主榜表 2、三轮均值表 9、分证据类表 3/10、停步耗时表 12、门控拒绝分布表 16 及双模型复核表 17–20）；未独立复现实验。
- 已核验来源：
  - [arXiv:2612.39207v1](https://arxiv.org/html/2612.39207v1)（`arXiv:2612.39207v1`）
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 到底测什么，以及相比前驱基准的增量

**测量对象**：RepoDiet（新加坡国立大学与北京大学联合提出）评测编码智能体的**代码删减判断与安全瘦身能力（code-deletion judgment）**——在真实成熟仓库演进过程中，准确识别并安全移除不再需要的历史兼容分支、过期弃用接口与内部死代码，同时绝不误删仍在受保护契约、打包入口点或版本兼容范围内的有效代码。基准从 `128` 个真实 Python 仓库的历史维护提交中提炼 `164` 项清理任务与 `1,635` 个必删单元，按证据来源分为三类（表 1）：**E1 版本兼容性清理**（`1,301` 单元、`81` 项纯任务）、**E2 过期弃用移除**（`177` 单元、`21` 项纯任务）与 **E3 内部死代码清理**（`157` 单元、`57` 项纯任务，另有 `5` 项混合任务）。

**相比前身基准的演化**：SWE-bench、FeatureBench、Commit0 等几乎所有仓库级基准都在评测“往代码库里增加或修改代码”，却忽视了真实工程中同等关键的“减法维护”——盲目删除可能破坏未测公共 API、破坏打包入口点或违背弃用时间表，而仅靠仓库单元测试根本拦不住静默契约破坏。RepoDiet 引入**安全门控 F1（Gated F1 = S_auto × F1）**：除了原仓测试套件外，门控 `S_auto` 强制校验 Python 目标版本兼容、已注册入口点（entry points）、代码生成产物与受保护公共 API / 未到期弃用期限，一旦违反任何一项合同即直接清零该补丁得分。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 实际怎样评测与公平比较协议

**多轮评测与静态基线对照**：主实验（表 6）在 `164` 项任务上共执行 `2,460` 次运行，涵盖 `5` 款编码智能体（`Claude Opus 5.5` 运行 1 轮、`Claude Haiku 5.5` 与 `Claude Sonnet 5.5` 运行于 Claude Code 各 3 轮、`GLM 5.3 Flash` 运行于 ZCode 3 轮、`DeepSeek V4.1 Flash` 运行于 DeepSeek Harness 3 轮）以及 `2` 套基于 Vulture 静态分析器的自动化清理流水线（置信度 `>=60` 与 `=100` 各 1 轮）。每轮输出补丁按单元级精确率 `P`、召回率 `R`（区分必删、可选不罚与多余删除）以及自动安全门控 `S_auto` 计算 `Gated F1`，并在附录中对超参考补丁的额外删除进行独立双模型与人工审查（表 17–20）验证排序稳健性。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 核心量化结果

- 证据来源：[arXiv:2612.39207v1](https://arxiv.org/html/2612.39207v1)（`Table 2; Table 7; Table 9; Table 12; Table 16`）
- 实验条件：表2（arXiv:2612.39207v1，128 个真实 Python 仓库的 164 项历史代码清理任务，涵盖 E1 过时兼容代码 81 题、E2 过期弃用接口 21 题、E3 内部死代码 57 题与 5 题混合任务，共 1,635 个必删代码单元；总实验 2,460 次运行）：5 款编码智能体与 2 套 Vulture 静态分析流水线的首轮安全门控均值 Mean gated F1（0–1）、门控前召回率 Recall、精确率 Precision、安全门控通过率 Gate pass rate、有命中任务数 Any hit（/164）与零多余删除满分任务数 Full credit（/164）。

| 系统 | Mean gated F1 (0–1) | Recall | Precision | Gate pass rate | Any hit | Full credit |
| --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.5 | 0.494 | 0.790 | 0.462 | 0.933 | 133 | 16 |
| Claude Haiku 5.5 | 0.455 | 0.755 | 0.425 | 0.902 | 126 | 16 |
| GLM 5.3 Flash | 0.415 | 0.775 | 0.399 | 0.835 | 120 | 8 |
| Claude Sonnet 5.5 | 0.410 | 0.467 | 0.472 | 0.927 | 93 | 32 |
| DeepSeek V4.1 Flash | 0.315 | 0.789 | 0.335 | 0.732 | 104 | 4 |
| Static pipeline (Vulture >= 60) | 0.167 | 0.210 | 0.224 | 0.835 | 43 | 9 |
| Static pipeline (Vulture = 100) | 0.147 | 0.183 | 0.194 | 0.860 | 36 | 8 |

**关键实验发现**：
1. **召回高但精确率极低，过度删除是全员通病**：`Claude Opus 5.5` 以 `0.494` Gated F1 居首（召回 `0.790` 但精确率仅 `0.462`，仅 `16/164` 题获零多余删除满分），全面碾压静态工具 Vulture（`0.167` / `0.147`）；但其余高召回模型（`Haiku 5.5` `0.455`、`GLM 5.3 Flash` `0.415`、`DeepSeek V4.1 Flash` `0.315`）均伴随严重过删。反观 `Claude Sonnet 5.5` 精确率最高（`0.472`）且零多余满分题数高达 `32` 题（为 Opus 的两倍），却因极度保守早停（中位仅 `8` 轮 / `50.7` 秒，表 12）导致召回率骤降至 `0.467`（E3 死代码零命中率达 `71.9%`）。
2. **仅靠仓库单元测试漏掉 38% 的破坏性删除**：跨 `2,132` 次智能体运行（表 16），共有 `339` 份补丁被安全门控拦截，其中 `210` 份未过原仓测试，而其余 **`129` 份（`38.1%`）全部通过了仓库单元测试**，仅靠额外契约门控（`70` 份误删受保护 API/未到期弃用、`51` 份破坏 Python 兼容、`7` 份模型生成、`1` 份入口点）才被截获。
3. **多余删除缺乏跨轮一致性**：在三轮重复实验中（表 7），虽然总体 Gated F1 波动极小（SD `0.004–0.010`，表 9），但跨 `227` 对全召回且过门控的任务，高达 **`80.2%`（`182/227`）在不同轮次中删掉了截然不同的多余代码块**（`DeepSeek` `93.0%`、`GLM` `91.4%`、`Haiku` `84.9%`），证明代理的多余删除很大程度上是随机游走而非稳定重构判断。
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 局限、混杂因素与未覆盖缺口

- **结论边界与混杂因素**：(1) 基准当前仅覆盖 Python 生态（`128` 个仓库），尚未纳入依赖静态类型系统与链接器进行死代码消元的 Go、Rust、TypeScript、Java 或 C++ 仓库；(2) `Claude Opus 5.5` 受成本限制仅运行 `1` 轮而其他 4 款智能体运行 `3` 轮，且评测跨三个不同脚手架（Claude Code / ZCode / DeepSeek Harness）且未纳入 OpenAI GPT-6 或 Gemini 4 系列模型；(3) 以历史人类清理提交作为参考真值天然存在“参考补丁本身未删尽的合法额外死代码”问题——作者通过额外审查规则 A/B/C（表 19–20）证实放宽合法额外删减后各模型均值提高 `0.01–0.04`，但精确率估计仍受参考提交边界约束。
- **还没有测什么与下一步控制**：尚未评测跨仓库依赖消费者感知（如下游库实际调用遥测）、大型单体仓多 PR 分阶段弃用计划，以及带代码评审人反馈的交互式瘦身。下一步应扩展至静态类型多语言仓库、补齐 GPT-6 与 Gemini 4 家族在统一脚手架下的 3 轮对照，并将可验证的合法额外删除纳入自动化增量真值库。
<!-- EVIDENCE:limitations:END -->
