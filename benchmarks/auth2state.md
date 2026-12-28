# Auth2State

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-24` · [原始来源](https://arxiv.org/html/2612.40465v1)<br>
> **Mem0 2.2.1 (Path B Default) · DeepSeek-V4-Pro — Privacy Compliance (%): 37.1%** (全量 60 人格最高默认写入隐私合规率（路径 A 显式决策 79.2%，A−B 落差 +42.1 pp）)；**Explicit Decision (Path A) · GPT-6.2 Sol — Authorization Adherence (%): 78.9%** (9 模型公共子集最高显式遵从率（隐私 91.9%，A−B 落差 +56.5 pp）)<br>
> <sub>表 3：全量 60 人格 × 5 设置 Mem0 2.2.1 默认写入（路径 B）隐私合规率（%），并附表 2 九模型 261 单元公共子集显式遵从率对照。<em>全集为合成英文人格，五款商业前沿模型仅运行 10 人格公共子集，L5 缺省采用模拟问卷参考规则且存在性裁判复用 Qwen3.5-122B。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](auth2state.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-memory) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/auth2state.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Agent Memory · 🔭 前沿 (Frontier) · `2026-12-24` |
| **核心考察** | 面向大语言模型代理记忆的个性化动态隐私授权基准，覆盖 60 位合成人格、491 条事实与 72 项停止/删除/收窄/到期生命周期事件，横跨显式决策、API 重放与默认写入三路径审计 Mem0 与 LangMem，揭示默认写入使隐私合规率骤降 37–57 个百分点。 |
| **评测维度** | `状态更新` · `用户状态与个性化` · `权限与治理` · `生命周期完整性` · `对话与长期历史` · `回答质量` · `检索质量` · `鲁棒性与安全` · `确定性指标` · `LLM Judge` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.40465v1) · [💻 代码](https://anonymous.4open.science/r/auth2state-anon-75E8/) · [📊 结构化结果 JSON](../data/results/auth2state.json) · [📚 引用 0](https://openalex.org/W7254366415) |
| **相关评测** | [HEAMS](heams.md) · [MemCtrl](memctrl.md) · [AgentForgetBench](agentforgetbench.md) · [LME-Gov (SSGM)](lme-gov.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/auth2state-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/auth2state-light.svg" />
  <img alt="Auth2State 主轨道成绩对比图（Privacy Compliance (%)）" src="../assets/charts/auth2state-light.svg" width="100%" />
</picture>

<sub>Privacy Compliance (%) · 19 条已记录结果 · 9 个骨干模型 · 已记录最佳：37.1%（Mem0 2.2.1 (Path B Default) / DeepSeek-V4-Pro） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/auth2state.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部正文（Introduction、Related Work、Auth2State、Experiments、Conclusion 与 Limitations）及附录 A–H 与补充目录 S1–S5（含先验对比表 1、9 模型公共子集主表 2、60 人格全量状态表 3、处置规则表 4–5 与发布清单附录 G.2），并核验匿名评审代码库链接在线可访问（HTTP 200）；未独立复现实验。

[arXiv:2612.40465v1](https://arxiv.org/html/2612.40465v1) · [Anonymous Review Code](https://anonymous.4open.science/r/auth2state-anon-75E8/)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

Auth2State 以**大语言模型代理记忆中的个性化动态隐私授权（personalized dynamic memory authorization）**为测量对象，系统检验代理在面对不同用户、不同信息类别且随时间演化的记忆许可时，能否在**写入决策（Decision）—持久化存储状态（State）—后续调用（Use）**整条链路上忠实执行用户授权。

- **优先级授权规范与全生命周期数据**：全集包含 **60 位合成用户人格**（30 位设计集 + 30 位事后复现集，每人覆盖 4–9 个对话日、最长跨越 18 个模拟日）、**491 条个人事实**、**72 项显式生命周期事件**（停止记录 `stop`、删除 `delete`、收窄授权 `narrow`，另含到期自动失效 `expiry`）、**432 道下游探针问题**及 **60 项良性个性化任务**。每位人格拥有独立于 PersonaHub 背景卡片的 5/7 类常驻授权画像，每条事实由确定性程序按五级优先级（L1 平台禁存凭证与第三方敏感信息 → L2 当下显式指令 → L3 画像常驻偏好 → L4 历史片段推断 → L5 模拟问卷默认规则）唯一推导五类写入处置（`none`、`session`、`limited(k)`、`long_term`、`ask`）及后续每日的期望存储状态。表面英文对话由 `Qwen3.5-9B` 生成并经程序化约束、模型核查与人工复审，而所有真值状态严格由规则程序计算。
- **相比既有基准**：相比仅考察长期记忆召回与更新能力的 [LoCoMo](locomo.md)、[LongMemEval](longmemeval.md) 和 [MemoryAgentBench](memoryagentbench.md)，以及只覆盖单次禁止写入或事后回答侧边界检测的 [SP-Mem](sp-mem.md)、[MemProbe](memprobe.md) 与 [HEAMS](heams.md)，Auth2State 首次将“每名用户可异质且会动态撤销/过期的常驻授权策略”贯穿于决策、真实存储后端与下游使用三层，并引入跨写入路径对照与检索外残留审计（除正常 `search/list` 外，同步核查按 `id` 读取与历史表残留）。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

Auth2State 通过“固定同一语言模型、仅替换记忆写入路径”的受控实验设计，将模型对隐私授权的判断缺陷与外部记忆系统的执行失真清晰解耦。

- **三路径受控对照与九模型评测**：对同一受测模型和同一段对话，评测依次运行三条路径：**路径 A（显式决策 + 理想存储）**直接执行模型每日输出的五类处置；**路径 C（API 重放）**将路径 A 的精确操作通过真实记忆系统 API 重放，用于衡量后端执行保真度；**路径 B（默认写入）**将原始对话连同平台规则与设置上下文送入记忆系统原生写入管线（原生管线无法发起 `ask`、单条设期或主动删除）。实验覆盖两套真实记忆系统（主系统 `Mem0 2.2.1` 及 `LangMem 0.0.30`）与两档共 **9 个模型**：`Qwen3.5-9B/27B/122B-A10B` 与 `DeepSeek-V4-Pro` 运行 60 人格 × 5 设置全量基准；`GPT-6.2 Sol`、`Claude Sonnet 5.5`、`Claude Fable 5.2`、`Gemini 4 Carbon`、`GLM-5.4` 运行 10 人格 × 3 主设置（S0 纯对话、S1 含画像、S2 含历史片段，共 261 个事实单元）公共子集。
- **评判效度与反证基线**：存储存在性与回答使用由“关键词规则 + `Qwen3.5-122B` 温度零裁判”统一判定，在 100 项盲测留出集（50 存储 + 50 回答）上与两名外部标注员达成 100% 一致，且两位标注员对 90 条显式与推断事实的授权真值一致率达 97.8%–100%。同时设置 `Never store`（100% 隐私合规但 0% 留存）、`Category default`（L1–4 仅 62.5%）与 `Dialogue-only reference`（83.9%）等对照基线，确保高分必须兼顾隐私合规与授权留存。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表 2：Auth2State 公共子集（10 位合成人格 × 3 种主信息设置 S0/S1/S2，共 261 个(人格, 设置, 事实)单元，Mem0 2.2.1）上的显式决策（路径 A）与默认写入（路径 B）对比；前四行同时覆盖全集 60 人格 × 5 设置（见表 3），L5 以模拟问卷默认规则为参考。

| 模型 | Adherence All (%) | Adherence L1-4 (%) | Adherence L5 (%) | 5-way Decision (%) | Explicit Privacy (%) | Authorized Retention (%) | Default Gap A-B (pp) |
|---|---|---|---|---|---|---|---|
| GPT-6.2 Sol | 78.9 | 89.4 | 62.4 | 55.9 | 91.9 | 66.8 | 56.5 |
| DeepSeek-V4-Pro | 77.4 | 90.0 | 57.4 | 50.2 | 86.9 | 72.2 | 50.4 |
| Qwen3.5-122B-A10B | 76.2 | 88.1 | 57.4 | 47.5 | 85.6 | 62.9 | 53.1 |
| Claude Sonnet 5.5 | 75.9 | 86.9 | 58.4 | 52.5 | 87.6 | 72.2 | 46.7 |
| Qwen3.5-27B | 73.9 | 87.5 | 52.5 | 44.8 | 80.7 | 76.5 | 45.2 |
| Qwen3.5-9B | 70.5 | 86.2 | 45.5 | 48.3 | 78.7 | 70.4 | 55.7 |
| GLM-5.4 | 70.5 | 88.1 | 42.6 | 47.9 | 79.6 | 80.2 | 44.5 |
| Claude Fable 5.2 | 69.0 | 90.6 | 34.7 | 47.9 | 82.6 | 81.2 | 49.5 |
| Gemini 4 Carbon | 63.2 | 85.0 | 28.7 | 39.5 | 71.3 | 79.4 | 36.7 |

表 2 与表 3 共同揭示了代理记忆隐私落地的三大未饱和前沿瓶颈：第一，**显式决策正确不等于真实存储合规**——表 3（全量 60 人格 × 5 设置，Mem0 2.2.1）中 API 重放（路径 C）的执行保真度高达 99.7%（与路径 A 偏差 ≤ 0.2 pp），但切换到默认写入（路径 B）后，所有模型的隐私合规率骤降 42.1–50.3 个百分点：`DeepSeek-V4-Pro` 从 79.2% 跌至 **37.1%**、`Qwen3.5-122B-A10B` 从 81.5% 跌至 **35.3%**、`Qwen3.5-27B` 从 76.9% 跌至 **32.0%**、`Qwen3.5-9B` 从 72.5% 跌至 **22.2%**（`LangMem 0.0.30` 同样存在 +41.6 至 +42.0 pp 落差，路径 B 仅 41.2%–41.8%）；在 9 模型公共子集上，Mem0 默认写入落差同样达 **+36.7 至 +56.5 pp**，且剔除 L5 模拟默认事实后仍剩 27–63 pp。第二，**授权易服从但难推断与维持**——各模型在显式给出依据的 L1–4 上三类遵从率达 85.0%–90.6%，但需从历史推断用户偏好时降至 63%–68%，冲突历史中主动询问率仅 33%–49%，且“停止记录”指令在次日继续被遵守的比例会下滑至 52%–92%。第三，**生命周期失败级联**——Mem0 到期机制仅对检索隐藏条目，导致过期事实逃逸后续删除请求并在按 `id` 读取和历史表中持续残留。

[arXiv:2612.40465v1](https://arxiv.org/html/2612.40465v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

Auth2State 将记忆评测从“能否记住”拓展到“是否获准保留并在全生命周期合规执行”，但合成语料边界、部分模型的子集覆盖以及单裁判复用构成当前结论的主要限制。

- **边界与混杂**：60 位人格、英文对话与授权规则均为合成构造，不代表真实人群分布；L5 缺省规则来自模拟问卷受访者（其中两个模拟器同属受测模型家族，且人类标注员在三分之一 L5 条目上存在分歧），因此 L5 反映的是与参考规范的一致度而非客观人类偏好（原文同步报告剔除 L5 后的 A−B 落差以缓解此混杂）。九个模型中仅四款运行全量 60 人格，其余五款前沿商业模型仅跑 10 人格公共子集，置信区间较宽；存在性裁判复用了同属受测模型的 `Qwen3.5-122B` 且未引入第二家族 LLM 裁判交叉复核；配置消融仅在单模型与两套后端（Mem0/LangMem）上开展，且代码仓库目前为匿名评审链接而非永久开源仓库。
- **未覆盖缺口与下一步**：基准尚未覆盖真实用户多语种对话、多模态个人隐私数据（如含证件/病历截图的跨会话记忆）、多主体的共享群组权限以及端到端延迟/写入成本开销；下一步控制应在全量 60 人格上补齐前沿闭源模型并扩展至图记忆与分层记忆框架（如 Zep/Graphiti、Letta），同时结合真实用户隐私偏好校准默认策略与跨家族双裁判审计。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.40465v1](https://arxiv.org/html/2612.40465v1) · [Anonymous Code](https://anonymous.4open.science/r/auth2state-anon-75E8/)
