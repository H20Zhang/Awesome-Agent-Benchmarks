# SWE-Quant

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-14` · [原始来源](https://arxiv.org/html/2612.21946v1)<br>
> **Unified Shell Harness · GPT-6.2-Sol — Overall Pass@1 (%): 53.5%** (19 款模型最高（单文件 62.2%，多文件 40.7%，触顶率 1.0%）)；**Unified Shell Harness · DeepSeek-V4.1-Flash — Overall Pass@1 (%): 47.5%** (开源权重最高（GPT-6.2-Astra 53.0%、Claude Opus 5.5 52.0%）)<br>
> <sub>表2：200 项 2026 年真实量化金融 PR 任务（12 个 Python 仓库、26,847 项双容器失效关闭测试，统一 50 步/1,200 秒脚手架），Overall Pass@1（%）。<em>50 步上限对高探索模型产生较强截断（触顶率最高 82%），仅覆 Python 量化库且完整容器集待录用后公开发布。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](swe-quant.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-coding) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/swe-quant.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Coding & SWE Agents · 🔭 前沿 (Frontier) · `2026-12-14` |
| **核心考察** | MAYU Lab、商汤与 SMU 发布的量化金融软件工程基准：200 项 2026 年真实 PR 任务覆盖 12 个机构级 Python 量化库与 26,847 项双容器失效关闭测试；19 款模型中 GPT-6.2-Sol 以 53.5% 领跑（多文件 40.7%），72.0% 失败源于静默数学/量化不变量缺陷。 |
| **评测维度** | `Issue 修复与补丁` · `仓库级工程与特性` · `调试与缺陷修复` · `代码与研究仓库` · `执行成功` · `鲁棒性与安全` · `效率与成本` · `确定性指标` · `可执行验证` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.21946v1) · [🌐 项目](https://swe-quant.github.io/) · [📊 结构化结果 JSON](../data/results/swe-quant.json) · [📚 引用 0](https://openalex.org/W7252400362) |
| **相关评测** | [DeeperSWE](deeperswe.md) · [SWE-Lancer](swe-lancer.md) · [GameSWE](gameswe.md) · [SWE-bench-Live](swe-bench-live.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/swe-quant-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/swe-quant-light.svg" />
  <img alt="SWE-Quant 主轨道成绩对比图（Overall Pass@1 (%)）" src="../assets/charts/swe-quant-light.svg" width="100%" />
</picture>

<sub>Overall Pass@1 (%) · 38 条已记录结果 · 17 个骨干模型 · 已记录最佳：53.5%（Unified Shell Harness / GPT-6.2 Sol） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/swe-quant.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 证据阅读状态

- 状态：`full-text-reviewed`（2026-12-28）
- 说明：已阅读原文全部正文（Introduction、Benchmark Construction & Dual-Container Fail-Closed Grading、Quantitative Invariants、Experiments、Domain Pillar & Failure Taxonomy Analysis、Limitations、Conclusion）及全部表格（表 2 全 19 款模型主榜、表 3 五大量化支柱细分、表 4 模型间 Jaccard 重叠及表 5 量化不变量分类），并核验项目主页 https://swe-quant.github.io/ 在线可访问；未独立复现实验。
- 已核验来源：
  - [arXiv:2612.21946v1](https://arxiv.org/html/2612.21946v1)（`arXiv:2612.21946v1`）
  - [SWE-Quant Project Page](https://swe-quant.github.io/)（`Project page`）
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 到底测什么，以及相比前驱基准的增量

**测量对象**：SWE-Quant（MAYU Lab、商汤与新加坡管理大学联合提出）评测编码智能体在真实机构级量化金融代码库中维护数学、金融与数值不变量的工程能力。基准包含 `200` 项来自 2026 年真实拉取请求（PR）的仓库级任务（`119` 项单文件、`81` 项多文件），覆盖 `12` 个生产级 Python 量化开源库（`skfolio`、`OptimalPortfolios`、`QuantInvestStrats`、`empyrical`、`alphalens`、`pyfolio`、`qlib`、`freqtrade`、`alpaca-py`、`jesse`、`arch`、`StochVolModels`）与 `26,847` 项可执行测试，横跨五大核心量化支柱（表 5）：**组合优化**（`66` 题：凸 QP/SOCP/CVaR 对偶、风险预算平价、PSD 协方差收缩）、**因子研究与归因**（`55` 题：时点对齐、零前视泄露、杠杆归一化）、**回测与交易执行**（`46` 题：资金上限手续费预留、止盈止损单序）、**计量经济学**（`19` 题：HAC/Newey–West 带宽核、GARCH 平稳性）以及 **随机波动率与 PDE**（`14` 题：Dupire 局部方差、Crank–Nicolson 边界质量守恒）。

**相比前身基准的演化**：SWE-bench Verified/Pro 与 SWE-bench Live 侧重通用 Web、CLI 与基础工具库，常规语法/逻辑错误占主导；而量化金融软件最致命的风险是**代码能无报错跑通却产生静默数学偏差或前视泄露**。SWE-Quant 首次在 2026 新近 PR 上建立大规模领域专属量化不变量验证套，并采用**双容器失效关闭（dual-container fail-closed）**隔离架构：智能体求解容器与评分容器物理分离，任何测试篡改、不完整解析或环境异常一律默认判失败，彻底杜绝假阳性。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 实际怎样评测与公平比较协议

**统一受控协议**：全部 `19` 款前沿模型（`13` 款闭源 + `6` 款开源权重）运行于完全一致的极简 Shell 编码脚手架，严格受限于 `50` 步与 `1,200` 秒单题预算，确保公平比较且同时暴露模型的步数效率与触顶行为（`Cap %`）。评分容器在干净基线提交上重放补丁并执行全部 `26,847` 项相关 Fail-to-Pass 与 Pass-to-Pass 回归测试，并按五大支柱与单/多文件维度分层统计，辅以八大家族领跑模型的两两 Jaccard 解题重叠度分析（表 4）。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 核心量化结果

- 证据来源：[arXiv:2612.21946v1](https://arxiv.org/html/2612.21946v1)（`Table 2; Table 3; Table 4; Table 5`）
- 实验条件：表2（arXiv:2612.21946v1，全部 200 项 2026 年真实 PR 量化金融仓库任务——跨 12 个机构级 Python 量化库与 26,847 项可执行测试，涵盖 119 项单文件与 81 项多文件修改；统一极简 Shell 脚手架、50 步与 1,200 秒硬上限、双容器失效关闭隔离评测）：全部 19 款参评模型（13 闭源 + 6 开源权重）的总体 Pass@1（%）、单文件/多文件 Pass@1（%）、平均步数、平均耗时（s）及触顶率 Cap（%）。

| 模型 | Overall Pass@1 (%) | Single-file (%) | Multi-file (%) | 平均步数 | 平均耗时 (s) | 触顶率 Cap (%) |
| --- | --- | --- | --- | --- | --- | --- |
| GPT-6.2-Sol | 53.5 | 62.2 | 40.7 | 14.5 | 259.2 | 1.0 |
| GPT-6.2-Astra | 53.0 | 61.3 | 40.7 | 13.7 | 219.2 | 3.5 |
| Claude Opus 5.5 | 52.0 | 60.5 | 39.5 | 15.2 | 352.8 | 10.0 |
| Claude Fable 5.1 | 48.5 | 57.1 | 35.8 | 24.1 | 473.4 | 15.5 |
| DeepSeek-V4.1-Flash | 47.5 | 58.0 | 32.1 | 35.5 | 665.9 | 48.5 |
| Claude Haiku 5.5 | 46.0 | 58.0 | 28.4 | 43.6 | 701.5 | 66.0 |
| GPT-5.6-Luna | 45.0 | 57.1 | 27.2 | 11.4 | 171.1 | 0.0 |
| MiniMax-M4 | 44.5 | 58.8 | 23.5 | 44.6 | 646.1 | 74.0 |
| Seed-2.1-Pro | 44.0 | 55.5 | 27.2 | 35.1 | 831.2 | 60.5 |
| Kimi-K3.1-Pro | 43.5 | 56.3 | 24.7 | 26.5 | 844.7 | 49.0 |
| Qwen3.8-Max | 43.0 | 55.5 | 24.7 | 44.1 | 850.1 | 82.0 |
| Seed-2.1-Turbo | 41.5 | 52.1 | 25.9 | 34.3 | 741.8 | 35.5 |
| GLM-5.2 | 41.5 | 53.8 | 23.5 | 43.2 | 718.0 | 66.0 |
| Claude Sonnet 5 | 40.5 | 53.8 | 21.0 | 33.9 | 530.7 | 39.0 |
| Seed-2.1-Lite | 40.0 | 52.9 | 21.0 | 39.9 | 680.4 | 55.0 |
| Qwen3.7-Max | 38.5 | 49.6 | 22.2 | 39.4 | 363.4 | 37.0 |
| Qwen3.6-Plus | 35.0 | 46.2 | 18.5 | 44.0 | 516.7 | 60.5 |
| Qwen3.6-35B-A3B | 33.0 | 45.4 | 14.8 | 44.9 | 229.3 | 62.5 |
| Qwen3.5-27B-A3B | 31.0 | 42.9 | 13.6 | 44.1 | 255.1 | 62.5 |

**关键实验发现**：
1. **最高分仅刚过半数，多文件任务全面跌破 41%**：`GPT-6.2-Sol`（`53.5%`）、`GPT-6.2-Astra`（`53.0%`）与 `Claude Opus 5.5`（`52.0%`）构成第一梯队，且以极低步数和几乎为零的触顶率完成（`13.7–15.2` 步、触顶率 `1.0%–10.0%`）；开源权重最佳为 `DeepSeek-V4.1-Flash`（`47.5%`，紧逼 `Claude Fable 5.1` 的 `48.5%`），`MiniMax-M4`（`44.5%`）与 `Kimi-K3.1-Pro`（`43.5%`）次之。但所有模型在 81 项多文件任务上骤降 `20–30 pp`，最高仅 `40.7%`。
2. **72.0% 失败为静默量化/回归缺陷而非通用编码错误**：对未通过补丁的根因剖析表明，高达 `72.0%` 属于违反领域数学约束或引入静默数值回归的错误（如丢弃风险预算约束、前视窗口错位、忽略开仓手续费预留或边界质量不守恒），而常规语法/软件工程错误仅占 `9.7%`。五大支柱中（表 3），**组合优化**最难（最高仅 `37.9%`），**因子研究**次之（最高 `52.7%`），而**计量经济学**相对较高（`68.4%–78.9%`）。
3. **步数效率与开源模型触顶分化明显**：除 OpenAI 与 Claude 头部模型外，多数模型频繁撞上 `50` 步 / `1,200` 秒上限（`Qwen3.8-Max` 达 `82.0%`、`MiniMax-M4` 达 `74.0%`、`Claude Haiku 5.5` 与 `GLM-5.2` 达 `66.0%`），且八大家族领跑模型之间的解题 Jaccard 重叠度仅 `0.667–0.860`（表 4），存在显著互补性。
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 局限、混杂因素与未覆盖缺口

- **结论边界与混杂因素**：(1) 统一 `50` 步 / `1,200` 秒硬预算虽然保证了公平对比，却对探索轮次较多的模型（如触顶率 `66%–82%` 的 `Qwen3.8-Max`、`MiniMax-M4`、`Haiku 5.5`）施加了更强截断效应，放宽步数上限可能改变中游位次；(2) 全集 `200` 题局限于 `12` 个 Python 开源量化研究库，未覆盖生产高频低延迟交易核心常用的 C++ / Rust / Kdb+ 代码库；(3) 论文尚未评测 Google Gemini 4 家族，且完整数据集标注为将在录用后公开发布（当前主页提供基准概览与榜单展示）。
- **还没有测什么与下一步控制**：基准聚焦历史 PR 的确定性单元测试，尚未评测实盘级行情回放性能（吞吐/延迟）、数值精度跨平台漂移以及非确定性蒙特卡洛定价的统计检验。下一步应公开完整容器镜像与 200 题测试集、增设更高步数预算（如 150–250 步）消融与 Gemini 4 家族基线，并扩展至 C++/Rust 量化执行引擎。
<!-- EVIDENCE:limitations:END -->
