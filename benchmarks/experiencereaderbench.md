# ExperienceReaderBench (ERB)

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-10` · [原始来源](https://arxiv.org/html/2612.16090v1)<br>
> **Team Summary (default) · Claude Fable 5.2 — Pair Accuracy (%): 62.8%** (14 模型默认强度最高（xhigh 达 65.6%；GPT-6.2 Astra 62.5%/63.5%，无记忆 <=4.2%）)；**Team Principles (default) · GPT-6.2 Astra — Pair Accuracy (%): 75.5%** (团队原则默认强度最高（xhigh 达 82.6%；精选 Local Cases 90.6%/95.6%）)<br>
> <sub>附录表 16：ERB 全集 384 组反事实状态对（14 模型默认推理强度，确定性动作精确匹配）发布条件 Team Summary 与 Team Principles 成对准确率（%）。<em>纯文本合成单步题不含检索与多轮误差累积，构造过程经 GPT-5.2 盲答过滤，且论文 v1 仅公布数据 SHA-256 尚未附外部仓库链接。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](experiencereaderbench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-memory) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/experiencereaderbench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Agent Memory · 🔭 前沿 (Frontier) · `2026-12-10` |
| **核心考察** | 面向代理经验阅读能力的反事实单步诊断基准（8 领域 128 虚构团队、384 组反事实状态对、3,840 条确定性输入），固定决策仅变换记忆形态（案例、显式规则、原则、团队摘要）与来源标签，揭示 14 款模型在团队摘要上最高仅 65.6% 且善遵规则不等于善读经验。 |
| **评测维度** | `长期召回` · `结构化记忆` · `记忆驱动行动` · `用户状态与个性化` · `文档与语料库` · `离线执行轨迹` · `回答质量` · `执行成功` · `确定性指标` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.16090v1) · [📊 结构化结果 JSON](../data/results/experiencereaderbench.json) · [📚 引用 0](https://openalex.org/W7250277600) |
| **相关评测** | [DC-Bench](dc-bench.md) · [LifeTrail](lifetrail.md) · [PantryBenchGen](pantrybenchgen.md) · [MEMPROBE](memprobe.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/experiencereaderbench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/experiencereaderbench-light.svg" />
  <img alt="ExperienceReaderBench (ERB) 主轨道成绩对比图（Pair Accuracy (%)）" src="../assets/charts/experiencereaderbench-light.svg" width="100%" />
</picture>

<sub>Pair Accuracy (%) · 52 条已记录结果 · 14 个骨干模型 · 已记录最佳：62.8%（Team Summary (default) / Claude Fable 5.2） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/experiencereaderbench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部正文（Introduction、Related Work、Task and Benchmark、Does ERB Measure Reading?、Experimental Setup、Results、Discussion、Conclusion 与 Limitations）及附录 A–E（含记忆形态对照表 1–2、8 领域 128 团队规模表 3、两跳证据删除表 4、规则与案例诊断表 5、来源标签控制表 6、外部人工核验表 8、发布数据 SHA-256 附录 D 与 14 模型全量发布条件成绩表 16/19）；未独立复现实验，论文 v1 公布数据哈希但尚未附公开仓库 URL。

[arXiv:2612.16090v1](https://arxiv.org/html/2612.16090v1)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

ExperienceReaderBench（ERB，微软与上海交通大学发布）以**语言模型在不依赖外部检索失败的情况下能否真正读懂并应用给定工作经验来决策下一步行动（experience reading）**为测量对象，通过固定决策场景和正确答案、仅变换所供经验的呈现形态（案例、显式规则、事实与原则、团队摘要）与来源标签，把“遵循明文规则”和“从过往经验中归纳并应用局部规则”彻底拆开衡量。

- **384 组反事实状态对与 8 领域 128 虚构团队**：ERB 涵盖 8 个服务领域（Airline、Business、Game、Outdoors、Retail、Sports、Telecom、Travel）× 4 类运营主题 × 4 个独立虚构团队 = **128 个团队**（32 开发团队 + 96 测试团队），内置 **384 条局部隐藏规则**（覆盖 `Stop`、`Transfer`、`Write` 三类行动家族、12 类线索原型各 32 组）、396 条工具规则与 **2,163 段经验库案例**（中位 91 词，模拟交班记录、质检复盘与交接笔记）。每个评测项是一组仅在一两行线索（如发信人是旅客本人还是内部同事代转）不同的反事实状态对（192 组直给案例 `Direct` + 192 组需两跳串联线索义与处置法的 `Indirect`），两态均精确匹配动作类别（`Ask`/`Read`/`Write`/`Transfer`/`Stop`）、工具名与必填参数才算答对一组。发布集包含 5 种条件共 **3,840 条输入**：`None`、`Local Cases`、`Local Cases + Distractors`、`Team Principles`、`Team Summary`（分析条件补全 `Local Rules`、`Bare Rules`、`Team Cases`、`Team Rules` 等网格）。
- **相比既有基准**：相比混合了写入、检索与行动全链路的 [Mem2ActBench](mem2actbench.md)、[MemoryArena](memoryarena.md) 与 [InMind](inmind.md)，以及直接把显式域策略放进提示词的政策遵循基准，ERB 首次固定输入证据、移除环境与检索干扰，以低成本确定性精确匹配检验同一批决策在“案例 vs. 明文规则 vs. 原则 vs. 团队摘要”形态下的阅读落差，并经外部双标注员审核（96 抽样对真值接受率 100.0%、384 显式规则接受率 95.1%）。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

ERB 无需交互环境与 LLM 裁判，单次 JSON 调用即完成确定性动作精确匹配评分，并内置四套反证效度检验防止先验猜测与提示捷径。

- **14 模型多推理强度对比**：评测涵盖 14 款前沿闭源与开源模型（8 款通过官方 API 在最低/默认/最高推理强度 `xhigh`/`max` 下以温度 1 运行：`GPT-6.2 Astra`、`GPT-6.2 Sol`、`Gemini 4 Carbon`、`Grok 4.7`、`Kimi K3.1 Pro`、`DeepSeek V4.1 Flash`、`Grok 4.6`、`GPT-5.2`；3 款开源模型经 vLLM 运行开/关思考模式：`Qwen3.5-27B`、`Qwen3.5-9B`、`Hy4`；另 3 款于全部 5 种发布条件运行：`Claude Fable 5.2`、`Claude Opus 5.5`、`GPT-6 Luna`）。所有模型共享同一提示模板、输出 JSON 架构与确定性评测器，网络基础设施错误重试不计分，统计显著性均按团队聚类 95% 自举检验。
- **四重效度反证控制**：(1) **无记忆下限**：任何模型在任意推理强度下不给经验均不超过 **4.2%** 成对准确率（80%–96% 状态对输出相同默认动作）；(2) **两跳必要性删除**（表 4）：在 192 组 Indirect 题中删去线索解释或处置案例均令前沿模型从 82%–93% 骤降至 19%–44%，两者全删归回 0%–3.6%；(3) **无关扰动不变性**：替换人名、重编 ID 或颠倒事实顺序对前沿模型无显著扰动；(4) **来源标签控制**（表 6）：将完全相同的 `Local Bare Rule` 贴上“团队主管核验政策”而非“同事过往经验”标签，即可令 `DeepSeek V4.1 Flash`（+19.8 pp）与 `GPT-6.2 Astra`（+18.8 pp）成对准确率飙升近 20 个百分点。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

附录表 16：ExperienceReaderBench (ERB) 全部 14 款模型在默认推理强度（Qwen3.5 与 Hy4 启用默认 thinking 模式）下于 5 种发布条件（384 组反事实状态对 × 5 条件 = 3,840 项确定性单步输入）的成对精确匹配准确率（Pair accuracy, %），要求同组两个仅差单条线索的状态均输出精确一致的动作、工具名与参数。

| 模型 | None (%) | Local Cases (%) | Local Cases + Distractors (%) | Team Principles (%) | Team Summary (%) |
|---|---|---|---|---|---|
| Claude Fable 5.2 | 2.9 | 91.4 | 93.0 | 73.7 | 62.8 |
| GPT-6.2 Astra | 3.1 | 90.6 | 90.6 | 75.5 | 62.5 |
| Grok 4.7 | 1.6 | 85.4 | 88.3 | 59.4 | 61.2 |
| Kimi K3.1 Pro | 2.1 | 86.2 | 85.2 | 61.2 | 59.4 |
| GPT-6.2 Sol | 3.1 | 85.9 | 85.2 | 69.0 | 59.1 |
| Gemini 4 Carbon | 1.0 | 88.0 | 83.3 | 62.5 | 57.0 |
| Hy4 | 1.6 | 77.1 | 63.8 | 57.6 | 57.0 |
| Grok 4.6 | 1.8 | 80.5 | 78.4 | 56.5 | 54.4 |
| GPT-6 Luna | 1.8 | 59.4 | 60.9 | 49.7 | 48.7 |
| Claude Opus 5.5 | 2.3 | 83.3 | 82.8 | 64.8 | 48.4 |
| Qwen3.5-27B | 1.6 | 60.7 | 54.2 | 31.0 | 40.1 |
| GPT-5.2 | 0.8 | 34.6 | 28.1 | 25.5 | 36.5 |
| Qwen3.5-9B | 2.6 | 53.9 | 51.0 | 30.2 | 35.4 |
| DeepSeek V4.1 Flash | 2.3 | 32.6 | 29.7 | 17.4 | 26.8 |

表 5 与附录表 16 揭示了代理经验记忆系统在实际部署形态下的显著未饱和鸿沟：第一，**实际记忆系统常存的团队级经验形态远未解决**——即便把推理强度拉到 `xhigh`/`max`，全部 14 款模型在 `Team Summary`（团队蒸馏摘要卡片）上最高也仅 **65.6%**（`Claude Fable 5.2` xhigh；默认强度最高 **62.8%**、`GPT-6.2 Astra` **62.5%**），在 `Team Principles`（团队级原则卡片）上最高仅 **82.6%**（`GPT-6.2 Astra` xhigh；默认强度最高 **75.5%**）。第二，**会遵守显式规则不等于会从经验中归纳规则**（表 5）：`GPT-5.2` 给定 `Local Rules` 可答对 **78.9%**，但换成 `Local Cases` 骤降至 **34.6%**（开 `xhigh` 反而微降至 32.3%）；在 `Local Rules` 上同处 86.2%–95.3% 第一梯队的 7 款模型，换成需组合推理的 `Local Principles` 后拉开高达 38 个百分点差距（组合代价 `-15.9` 至 `-54.4` pp）。第三，**模型与记忆形态强耦合**——在给定精选 `Local Cases` 时前沿模型可达 85%–95.6%，但 `Claude` 与 `GPT-6.2` 家族显著偏爱 `Team Principles` 胜过 `Team Summary`（+9.9 至 +19.0 pp），而中小模型（`Qwen3.5`、`GPT-5.2`）恰恰相反，说明“最佳记忆写入格式取决于读取它的模型”。

[arXiv:2612.16090v1](https://arxiv.org/html/2612.16090v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

ExperienceReaderBench 首次以低成本反事实状态对将“经验阅读”从检索和环境交互中剥离出来，但单步合成设定、单模型构造过滤以及待补齐的公开仓库链接仍是主要限制。

- **边界与混杂**：全集为纯文本英文单步决策题，不反映多轮工具交互中的错误累积；128 支团队与 2,163 条笔记在结构规范下由 LLM 辅助起草并经人工修订，较真实企业工单更规整。真值答案经构造校验与外部双人审核确认，而非由可执行规则解释器自动求值；此外在构造阶段使用 `GPT-5.2` 筛除无记忆即可猜中的题对，使 `GPT-5.2` 的极低无记忆基线部分受过滤选择效应影响（其余 13 款模型提供了独立验证）；且外部验证显示团队摘要卡片在部分难题上本身存在信息损失（表 8 中 77 题困难子集双人认定团队卡片充分的比例仅 61.0%）；另论文 v1 公布了 `test.jsonl` 与 `item_metadata.jsonl` 的 SHA-256 哈希，但尚未提供可点击的公开 GitHub/HuggingFace 下载链接。
- **未覆盖缺口与下一步**：基准固定给定相关经验、未耦合上游记忆检索误差，也未验证 ERB 诊断画像是否能跨更多模型定量预测真实多轮代理环境的端到端增益（附录 C 仅在两款模型上做了小规模示例）；下一步控制应核验数据与评测脚本的公开发布链接、为可计算线索引入可执行规则校验器，并将 ERB 经验阅读诊断与端到端检索+多步工具执行基准联测。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.16090v1](https://arxiv.org/html/2612.16090v1)
