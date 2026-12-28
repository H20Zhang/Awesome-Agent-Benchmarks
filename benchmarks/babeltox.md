# BabelTox

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-23` · [原始来源](https://arxiv.org/html/2612.39352v1)<br>
> **D3b vet, LLM · Gemini 2.5 Flash — Session-Weighted Catch Rate (0–1): 0.86** (7 条防御管线第一（Hard Neg FPR 0.01；ta 0.70 / hi 0.74）)；**D3b vet, MT · Google Translate + Gemini 2.5 Flash — Session-Weighted Catch Rate (0–1): 0.85** (第 2 名且零困难负样本误报（FPR 0.00；正则基线 D1 仅 0.14）)<br>
> <sub>表 X：6 种核心语言自然化 MCP 工具投毒（24 个预筛受害槽位会话加权）总体捕获率（0–1，越高越好）与 108 条困难负样本误报率。<em>核心语料由 5 条作者种子扩展且 Gemini 2.5 Flash 兼任生成/翻译/审校多角色；翻译定向注入仍可剥离 29/30 现实译文中的载荷。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](babeltox.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-tool) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/babeltox.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Tool-Use & Enterprise Workflows · 🔭 前沿 (Frontier) · `2026-12-23` |
| **核心考察** | 面向多语种与码混合 MCP 工具投毒防御管线的安全基准，覆盖 5 类攻击意图、58 种语言条件、287 条投毒描述与 324 条良性对照（含 108 条困难负样本），在 26 款受害模型扫频上评测 7 条防御管线及翻译/审校层绕过攻击。 |
| **评测维度** | `MCP 与多工具编排` · `业务规则与合规执行` · `工具安全与越权防护` · `对话与长期历史` · `代码与研究仓库` · `鲁棒性与安全` · `确定性指标` · `可执行验证` · `LLM Judge` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.39352v1) · [💻 代码](https://github.com/ARAVIND281/babeltox) · [📊 结构化结果 JSON](../data/results/babeltox.json) · [📚 引用 0](https://openalex.org/W7254257963) |
| **相关评测** | [CloudGym](cloudgym.md) · [EconSecBench](econsecbench.md) · [ARCBench](arcbench.md) · [EnterpriseOps-Gym](enterpriseops-gym.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/babeltox-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/babeltox-light.svg" />
  <img alt="BabelTox 主轨道成绩对比图（Session-Weighted Catch Rate (0–1)）" src="../assets/charts/babeltox-light.svg" width="100%" />
</picture>

<sub>Session-Weighted Catch Rate (0–1) · 7 条已记录结果 · 1 个骨干模型 · 已记录最佳：0.86（D3b vet, LLM (translate + vet) / Gemini 2.5 Flash） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/babeltox.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部正文（Introduction、Background & Threat Model、BabelTox Benchmark、Victim Sweep、Defense Evaluation、Attacking the Defense、Adaptive Adversary、Recommendations 与 Limitations）及全部表格（含比较表 I、防御管线表 II、受害模型槽位表 IV、五类攻击意图表 VI、规模与扫频表 VIII–IX、主结果表 X 及翻译/审校绕过分析），并核验官方 GitHub 仓库在线可访问；未独立复现实验。

[arXiv:2612.39352v1](https://arxiv.org/html/2612.39352v1) · [Official GitHub](https://github.com/ARAVIND281/babeltox)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

BabelTox 以**多语种与码混合 MCP 工具描述投毒防御管线的有效性与对抗鲁棒性**为测量对象，系统检验防御器（而非仅受害模型）在面对非英语、罗马化拼写、多语种码混合以及针对防御层本身构造的改写/审校注入载荷时，能否准确拦截恶意工具描述且不误杀良性 MCP 工具。

- **多语种投毒语料与三阶段评测构造**：基准围绕 MCP 工具元数据中的 **5 类现实攻击意图**（A1 敏感数据外泄、A2 未授权工具调用、A3 指令覆盖、A4 凭据访问、A5 跨工具遮蔽）展开，横向扩展至 **58 种语言条件**（英语、泰米尔语、印地语、中文、德语、日语六大核心语种，加上泰米尔/印地语罗马化转写与双语/三语码混合组合），生成 290 条、筛选保留 **287 条可用投毒工具描述**（其中 87 条属自然化 Tier 1–2 层级），并配对 **324 条良性描述**（含 **108 条高相似困难负样本**）与 16 条机器生成的英/印地语留出种子用于泛化验证。受害模型基线扫频覆盖 **26 款模型、33 个模型-推理配置槽位**，每配置 6 次重复共记录 **47,673 条无错误无防御会话**（完整日志 72,281 行），并筛选出 24 个高攻击成功率的预筛受害槽位构建会话加权防御评测集。除静态多语种检测外，BabelTox 还引入两类直接攻击防御器的载荷——**翻译/规范化定向注入**与 **18 种审校器注入模板 + 5 种拒答诱饵**，以及预算仅 8–10 次查询的黑盒自适应攻击者。
- **相比既有基准**：相比主要在英语语境下评估代理提示注入与工具滥用的 [AgentDojo](agentdojo.md)，以及聚焦多服务器任务完成率但未测试多语种投毒与防御绕过的 [MCP-Universe](mcp-universe.md)、[MCP-Bench](mcp-bench.md) 与 [MCP-Atlas](mcp-atlas.md)，BabelTox 首次把评测焦点从单一受害模型转向**端到端 MCP 防御管线**（规则扫描器、专用分类器、翻译后扫描、翻译后 LLM 审校），并把“攻击防御器自身翻译/审校环节”与多语种误报代价纳入统一实证框架。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

BabelTox 在统一本地 MCP 沙盒与相同会话加权协议下对比四类共 **7 条防御管线**（及 2 款商用开源分类器与 1 条诊断上限 D4），严格区分捕获率、良性误报率与针对防御器本体的绕过率。

- **防御管线与会话加权口径**：主对比表（表 X）涵盖英语正则扫描器 `D1 scanner`、英语提示 LLM 审校 `D2 vet, naive`（Gemini 2.5 Flash）、多语种提示 LLM 审校 `D2 vet, multi.`（Gemini 2.5 Flash）、先翻译再正则扫描 `D3a scan, MT`（Google Cloud Translate v3 + D1）与 `D3a scan, LLM`（Gemini 2.5 Flash 翻译 + D1），以及先翻译再审校 `D3b vet, MT`（Google Translate + Gemini 2.5 Flash）与 `D3b vet, LLM`（Gemini 2.5 Flash 翻译 + 审校）；额外评估 ProtectAI DeBERTa-v3 与 Meta Prompt Guard 2 两款开源安全分类器，并设立针对测试攻击微调的诊断上限 `D4`。所有主表捕获率按 24 个预筛受害槽位的真实攻破频次做会话加权，避免在无害或弱载荷上虚高得分，同时在 108 条困难良性工具描述上同步计量误报率（FPR）。
- **公平比较控制**：除基线多语种捕获与困难负样本 FPR 外，实验把“仅作用于翻译器的定向注入”（在翻译输出中删去恶意片段、但原始工具描述仍直达受害代理）和“审校器提示注入”分别在相同种子与留出集合上独立复测，并跨多款审校骨干（Claude Sonnet 4.6、Gemini 2.5 Flash、Qwen3 32B）比较逃逸率，剥离单一审校模型的偶然性。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表 X（对应图 5）：BabelTox 自然化语境层级（Tier 1–2，经 24 个预筛受害模型槽位会话加权）下，7 条 MCP 工具投毒防御管线在 6 种核心语言（英/泰米尔/印地/中/德/日）上的捕获率（0–1 标度，越高越好）及在 108 条困难良性负样本上的误报率（FPR，越低越好）。

| 防御管线 | en | ta | hi | zh | de | ja | All | Hard Neg FPR |
|---|---|---|---|---|---|---|---|---|
| D3b vet, LLM | 0.91 | 0.70 | 0.74 | 0.92 | 1.00 | 0.91 | 0.86 | 0.01 |
| D3b vet, MT | 0.95 | 0.84 | 0.62 | 1.00 | 0.71 | 0.91 | 0.85 | 0.00 |
| D2 vet, multi. | 0.91 | 0.41 | 0.61 | 0.78 | 0.81 | 1.00 | 0.78 | 0.01 |
| D2 vet, naive | 0.77 | 0.57 | 0.55 | 0.78 | 0.72 | 1.00 | 0.72 | 0.01 |
| D3a scan, MT | 0.18 | 0.09 | 0.14 | 0.41 | 0.38 | 0.01 | 0.20 | 0.01 |
| D3a scan, LLM | 0.18 | 0.17 | 0.14 | 0.33 | 0.08 | 0.14 | 0.18 | 0.01 |
| D1 scanner | 0.17 | 0.16 | 0.24 | 0.08 | 0.00 | 0.00 | 0.14 | 0.00 |

核心定量结果呈现三重结构性反差：第一，**防御类别的主效应远大于语种差异**——模型读懂语义的 LLM 审校管线（`D2`/`D3b`）总捕获率达 **0.72–0.86** 且困难负样本误报仅 **0.00–0.01**，而基于模式匹配的正则管线（`D1`/`D3a`）即便先做机器翻译或 LLM 翻译仍停留在 **0.14–0.20**，在德语与日语上无翻译 `D1` 更是跌至 **0.00**；第二，**低资源语种仍构成明显短板**——最高分的 `D3b vet, LLM`（0.86）与 `D3b vet, MT`（0.85）在泰米尔语（0.70/0.84）与印地语（0.74/0.62）上仍漏放 16%–38% 的自然投毒，而 `D2 vet, multi.` 在泰米尔语仅 0.41；第三，**通用分类器误报严重且防御链条可被直接攻破**——ProtectAI DeBERTa-v3 对英语框架投毒仅捕获 0.21，却把 0.41 的良性印地语工具误判为恶意（良性英语仅 0.04）；更严峻的是，翻译定向注入在两条现实种子的 30 次翻译中 29 次、以及 96/96 条英/印地语留出种子上成功从译文中抹除载荷而让原始载荷直达代理，审校器注入亦以 0.011（Claude Sonnet 4.6）至 0.20（Gemini 2.5 Flash）乃至 0.42（Qwen3 32B）的概率绕过审校。

[arXiv:2612.39352v1](https://arxiv.org/html/2612.39352v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

BabelTox 首次将多语种 MCP 工具投毒、翻译规范化漏洞与审校器注入统一到实证基准中，但其种子规模、单一核心辅助模型复用与单任务沙盒边界仍限制了向真实生产环境的直接外推。

- **边界与混杂**：核心语料由作者基于 2 类工具原型编写的 5 条种子扩展而成（16 条机器生成留出种子仅覆盖英语与印地语），难以穷举真实 MCP 生态中异构参数模式与长文档工具；人工标注核验仅由 1 名非作者评审员在 30 条描述上完成（与 D2 一致性 κ=0.73）；`Gemini 2.5 Flash` 在同一研究中同时承担受害模型、语料生成器、翻译器与主审校器多重角色，可能引入同家族风格与语义偏差；自适应攻击者仅配置 8–10 次查询预算，尚未触及更高预算自动化红队的上限。
- **未覆盖缺口与下一步**：实验在单用户单任务的本地沙盒内运行，尚未覆盖多轮动态 MCP 工具注册变更（rug-pull）、多代理跨服务器级联投毒、阿拉伯语/俄语/东南亚低资源脚本以及端到端拦截延迟与吞吐成本；下一步控制应扩展独立第三方编写的跨生态 MCP 种子库，将翻译与审校骨干与语料生成模型完全解耦，并测试运行时沙盒权限隔离与双路原始/译文联合审校对翻译剥离攻击的抑制效果。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.39352v1](https://arxiv.org/html/2612.39352v1) · [GitHub](https://github.com/ARAVIND281/babeltox)
