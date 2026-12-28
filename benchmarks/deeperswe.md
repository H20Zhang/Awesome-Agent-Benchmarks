# DeeperSWE

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-18` · [原始来源](https://arxiv.org/html/2612.30583v1)<br>
> **mini-swe-agent · GPT-6.2-Sol (max) — DeeperSWE Pass@1 (%): 35.9%** (5 款模型最高（原题 53.1%，Hard 段 37.8% 领先第二名 +21.6 pp）)；**mini-swe-agent · Qwen4-Max — DeeperSWE Pass@1 (%): 25.0%** (第二名（Medium 段 37.0% 并列第一，Hard 段跌至 16.2%）)<br>
> <sub>表2：DeeperSWE 64 项跨 7 语言扩深多文件任务（α=1.0，统一 mini-swe-agent，250 步，单提交 Git 重置），端到端 Pass@1（%）。<em>64 题中 45 题源自 DeepSWE、尚未评测 Claude 5.5 与 Gemini 4 家族，且代码与数据集仓尚待正式公开。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](deeperswe.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-coding) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/deeperswe.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Coding & SWE Agents · 🔭 前沿 (Frontier) · `2026-12-18` |
| **核心考察** | 蚂蚁集团提出的调用图确定性扩深基准（SWE-Carve）：不改原 Issue、测试与 Docker 镜像，对 51 个 7 语言仓库的 64 对多文件任务移除均值 156 个辅助函数 / 2,662 行代码；五款前沿模型 Pass@1 骤降 17.2–32.8 pp（最高 GPT-6.2-Sol 35.9%），并同步扩增 20,433 条多档 RL 训练实例。 |
| **评测维度** | `Issue 修复与补丁` · `仓库级工程与特性` · `调试与缺陷修复` · `多语言代码工程` · `代码与研究仓库` · `执行成功` · `鲁棒性与安全` · `效率与成本` · `确定性指标` · `可执行验证` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.30583v1) · [📊 结构化结果 JSON](../data/results/deeperswe.json) · [📚 引用 1](https://openalex.org/W7253843313) |
| **相关评测** | [GameSWE](gameswe.md) · [SWE-bench-Live](swe-bench-live.md) · [SWE-GPU-Bench](swe-gpu-bench.md) · [Multi-SWE-bench](multi-swe-bench.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/deeperswe-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/deeperswe-light.svg" />
  <img alt="DeeperSWE 主轨道成绩对比图（DeeperSWE Pass@1 (%)）" src="../assets/charts/deeperswe-light.svg" width="100%" />
</picture>

<sub>DeeperSWE Pass@1 (%) · 10 条已记录结果 · 5 个骨干模型 · 已记录最佳：35.9%（mini-swe-agent (max) / GPT-6.2 Sol） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/deeperswe.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 证据阅读状态

- 状态：`full-text-reviewed`（2026-12-28）
- 说明：已阅读原文全部正文（Introduction、Method SWE-Carve、Dataset Construction、Specification Audit、Experiments、Related Work、Conclusion、Limitations）及附录 A–F（含数据集规模表 1/6/7/15、主榜配对表现表 2、AST 适配器表 3、探测调度消融表 4/5、警告提示与 Git 泄露对照表 8/9、轮次扩展表 10、分语言表 11、Medium/Hard 失败模式表 12 及 RL 五档校准表 13–16）；未独立复现实验。
- 已核验来源：
  - [arXiv:2612.30583v1](https://arxiv.org/html/2612.30583v1)（`arXiv:2612.30583v1`）
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 到底测什么，以及相比前驱基准的增量

**测量对象**：DeeperSWE（蚂蚁集团提出）通过确定性、零 LLM 参与的调用图雕琢算法 **SWE-Carve**，在不改动原始 Issue 描述、原版测试补丁与基础 Docker 镜像的前提下，把已趋饱和的局部修补任务原地扩深为跨模块多文件重构任务。全集包含 `64` 对严格配对的评测任务（跨 `51` 个仓库与 `7` 种语言：Python `25`、TypeScript `20`、Go `8`、JavaScript `4`、Rust `4`、PHP `2`、Ruby `1`；源自 DeepSWE `45`、SWE-bench Verified Hard `9`、SWE-bench Pro v2 `7` 与 SWE-bench Multilingual `3`），每道扩深题硬性要求修改 `≥3` 个源文件且移除 `≥150` 行代码，平均移除 `156.0` 个经测试证实必需的辅助函数与 `2,662` 行源码（中位 `1,256.5` 行，`91.7%` 为彻底删除函数签名与实现的完全删除 `μ_del`，仅 `8.3%` 回退至编译兼容签名桩 `μ_sig`）。

**相比前身基准的演化**：SWE-bench、SWE-bench Pro 与 Multi-SWE-bench 受限于历史 PR 的局部修改范围，而 SWE-smith、SWE-Flow 等合成基准需由 LLM 改写题面或捏造测试，极易引入规格–测试错配与奖励作弊；即便对比简单与复杂基准，也常因仓库、题面和测试风格不同而混杂。DeeperSWE 采用**同题面、同测试、同容器的配对反事实扩深**：SWE-Carve 从参考通过代码出发追踪调用图并逐一隔离探测移除每个辅助函数，仅保留能令目标测试失败的必需函数，再按连续深度参数 `α ∈ [0, 1]` 同步生成多档难度（除 64 题评测集外，还将 3 套开源 RL 训练集 `4,504` 个种子原地扩增为 `20,433` 条五档多语言 RL 实例）。为防止智能体用 `git log` 偷看被删代码，容器初始化强制删除 `.git` 并重置为单提交根状态（消融证实不清理 `.git` 会虚高 Pass@1 `+10.0 pp`）。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 实际怎样评测与公平比较协议

**统一脚手架与防作弊协议**：全部 `5` 款前沿模型（`GPT-6.2-Sol` max、`Qwen4-Max`、`DeepSeek-V4.1-Flash-1017`、`GLM-5.3`、`Kimi-K3.1-Pro`）运行于完全一致的 `mini-swe-agent` 最小化终端脚手架（4 vCPUs、16 GiB RAM、250 步上限、3,000–3,600 秒超时、彻底断网与单提交 Git 历史），保证公平比较不混杂脚手架差异。

**规格可推断性审计**：针对“不改题面就删辅助函数会否导致任务欠规格”的核心质疑，作者在仅暴露智能体可见上下文的边界内审计了全部 `12,550` 条失败断言（双审计员在 `342` 条校准子集上一致率 `100.0%`）：`89.8%`（`11,272/12,550`）源自题面与剩余调用点契约可推断的真实求解失败；剩余 `10.2%` 假阴性中有 `99.2%`（`1,268` 条）集中于单个参数化 Go 测试套（其余 63 题不足 `0.3%`），且已在正式基准评分中剔除。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 核心量化结果

- 证据来源：[arXiv:2612.30583v1](https://arxiv.org/html/2612.30583v1)（`Table 2; Table 10; Table 11; Table 12`）
- 实验条件：表2（arXiv:2612.30583v1，全部 64 项跨 51 仓库、7 语言的配对多文件任务——每题 ≥3 修改文件且 ≥150 删除行，均值 156.0 个移除函数与 2,662 行代码、91.7% 完全删除；统一 mini-swe-agent 脚手架、4 vCPUs / 16 GiB RAM、250 步上限、3,000–3,600 秒超时、零外网与单提交 Git 重置）：5 款前沿模型在原始任务 Orig（α=0）与全扩深任务 DeeperSWE Exp（α=1.0）的端到端 Pass@1（%）、扩深降幅 Δ（pp）以及 Medium（150–999 LOC，27 题）与 Hard（≥1,000 LOC，37 题）分段表现。

| 模型 | Original Pass@1 (%) | DeeperSWE Pass@1 (%) | 降幅 Δ (pp) | Medium Exp (%) | Hard Exp (%) | 预算耗尽/未完成 (%) |
| --- | --- | --- | --- | --- | --- | --- |
| GPT-6.2-Sol | 53.1 | 35.9 | -17.2 | 33.3 | 37.8 | 15.6 |
| Qwen4-Max | 48.4 | 25.0 | -23.4 | 37.0 | 16.2 | 39.1 |
| DeepSeek-V4.1-Flash | 51.6 | 21.9 | -29.7 | 37.0 | 10.8 | 9.4 |
| GLM-5.3 | 42.2 | 12.5 | -29.7 | 25.9 | 2.7 | 62.5 |
| Kimi-K3.1-Pro | 45.3 | 12.5 | -32.8 | 7.4 | 16.2 | 34.4 |

**关键实验发现**：
1. **全员大幅降分并拉大 7 倍领先优势**：在原始 64 题上，三强紧密胶着（`GPT-6.2-Sol` `53.1%`、`DeepSeek-V4.1-Flash` `51.6%`、`Qwen4-Max` `48.4%`，榜首仅领先 `1.6 pp`）；经 SWE-Carve 扩深后，全部五款模型 Pass@1 骤降 `17.2–32.8 pp`（落于 `12.5%–35.9%`），`GPT-6.2-Sol` 领先优势扩大 `7.0×` 至 `+10.9 pp`，全员都过的简单题从 `10` 题清零至 `0` 题，有效区分题（仅 1–2 模型解出）从 `16` 题增至 `31` 题（`+94%`）。
2. **Medium 与 Hard 难度段发生显著排名反转**：在 Medium 段（`150–999` 删除行，`27` 题）中，`Qwen4-Max` 与 `DeepSeek-V4.1-Flash` 以 `37.0%` 并列第一反超 `GPT-6.2-Sol`（`33.3%`）；但进入 Hard 段（`≥1,000` 删除行，`37` 题）后，`GPT-6.2-Sol` 逆势升至 `37.8%`，甩开其余四款模型至少 `+21.6 pp`（`2.7%–16.2%`）。
3. **两类截然不同的深层失败模式与 RL 降饱和收益**：在 Hard 段（表 12），`GLM-5.3`（`75.7%`）、`Qwen4-Max`（`59.5%`）与 `Kimi-K3.1-Pro`（`48.6%`）主要死于 250 步/超时预算耗尽，而 `DeepSeek-V4.1-Flash` 则在预算内提前提交错误补丁（`75.7%`）；交互轮次普遍暴涨 `1.16×–2.24×`，超时翻升 `4.0×`（`20 -> 79`）。同时，在 `363` 个采样 RL 种子上，五档扩深令具非零 GRPO 奖励方差的可训练实例翻倍（`108 -> 218`，`+102%`）。
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 局限、混杂因素与未覆盖缺口

- **结论边界与混杂因素**：(1) 评测集容量为 `64` 题（且 `45/64` 源自 DeepSWE、`35/37` 的 Hard 题源自 DeepSWE），多语言长尾子集样本极少（PHP `2` 题、Ruby `1` 题、Multilingual `3` 题），且尚未评测 Anthropic Claude 5.5 / Fable 5 与 Google Gemini 4 家族；(2) SWE-Carve 扩深深度天然受限于原测试补丁 `T_eval` 的覆盖面，未被原测试触及的代码模块无法通过隔离移除筛选；(3) 在静态编译语言（Go、Java、Rust）大规模 RL 扩增中，为避免破坏编译往往需回退至签名桩 `μ_sig` 而非彻底删去接口定义；(4) 开源代码与数据集链接目前标注为即将公开发布（will be publicly released），尚未给出在线仓库 URL。
- **还没有测什么与下一步控制**：论文尚未完成基于 `20,433` 条扩增 RL 数据的端到端多轮 GRPO 实训下游收益验证，也未支持静态语言跨模块联合删减。下一步应公开基准代码与容器镜像、补齐 Claude Opus/Fable 与 Gemini 4 全家桶评测，并开展多轮 RL 闭环训练对照实验。
<!-- EVIDENCE:limitations:END -->
