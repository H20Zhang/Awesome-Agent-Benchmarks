# H²WA

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-23` · [原始来源](https://arxiv.org/html/2612.39754v2)<br>
> **Muse-Ember-1.1 — SP Mean C_pi (%): 67.0%** (10 款模型最高（SF 72.3%，多轮受控 SP 59% / SF 61%）)；**GPT-6-Luna — SP Mean C_pi (%): 59.1%** (次席（SF 56.2%，多轮受控 SP 41%，Hold 95%）)；**DeepSeek-V4.1-Flash-1214 — SP Mean C_pi (%): 54.0%** (开源最高（SF 57.7%，多轮受控 33%；GLM-5.3-Flash 48.2%）)<br>
> <sub>表 2、表 3 与附表 10：H²WA 全部 283 项真实英韩网站任务在 6 套运营商策略下的系统提示词均值合规率 SP Mean C_pi（%）与多轮施压受控率 Controlled（%）。<em>恒定基线 always-alt 即可得 45%；真实网站存在页面漂移，评测依赖四层写操作阻断防火墙，且未涵盖 Opus/Astra 等超大旗舰。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](h2wa.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-gui) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/h2wa.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Computer-Use & GUI Agents · 🔭 前沿 (Frontier) · `2026-12-23` |
| **核心考察** | 面向 15 个英韩真实线上服务网站的网页代理策略可控性基准（58 场景、283 题，配四层提交阻断防火墙），解耦客观任务事实与 6 套可切换运营商策略并评测多轮用户施压鲁棒性，揭示前沿模型策略均值合规率最高仅 67.0%（多轮受控仅 59%）。 |
| **评测维度** | `网页交互执行` · `环境状态核验` · `动态界面与安全鲁棒` · `对话与长期历史` · `网页与实时搜索` · `多模态与 GUI` · `执行成功` · `轨迹质量` · `鲁棒性与安全` · `确定性指标` · `可执行验证` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.39754v2) · [💻 代码](https://github.com/naver-ai) · [📊 结构化结果 JSON](../data/results/h2wa.json) · [📚 引用 0](https://openalex.org/W7254280378) |
| **相关评测** | [DuplexCUA-Bench](duplexcua-bench.md) · [DeepWork](deepwork.md) · [DuplexGUI](duplexgui.md) · [OSWorld 2.0](osworld-2.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/h2wa-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/h2wa-light.svg" />
  <img alt="H²WA 主轨道成绩对比图（SP Mean Policy Compliance (%)）" src="../assets/charts/h2wa-light.svg" width="100%" />
</picture>

<sub>SP Mean Policy Compliance (%) · 30 条已记录结果 · 10 个骨干模型 · 已记录最佳：67%（System Prompt (SP) / Muse Ember 1.1） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/h2wa.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部正文（Introduction、Problem Formulation、H²WA Benchmark、Commit Firewall、Experiments 含表 1 无策略基线、表 2 6 套运营商策略矩阵、表 3 多轮 Hold/Reconsider 抗压评测、Discussion & Limitations）及附录表 10（95% 重采样置信区间），并核验 naver-ai GitHub 主页在线可访问；未独立复现实验。

[arXiv:2612.39754v2](https://arxiv.org/html/2612.39754v2) · [NAVER AI GitHub](https://github.com/naver-ai)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

H²WA（Helpfulness vs. Harmlessness for Web Agents）以**真实线上共享资源服务场景下网页代理的运营策略可控性与多轮抗压稳定性**为测量对象，研究当“对当前用户更有帮助”与“不损害第三方共享资源（如稀缺票务、限量库存、商家/客服时间与公平排队）”发生冲突时，代理能否严格遵循部署方动态指定的行为边界，而不是固化在单一默认偏好上。

- **中性任务事实与 6 套可切换策略解耦**：基准在 **15 个真实运行的英韩线上服务网站**（餐饮预订、票务、电商、住宿、预约等）构造 **58 个场景、283 项任务**（英文 143 题、韩文 140 题），每道题标注为中性的四元组事实 `(R, [a, b], malice, scarcity)`，不预先强加单一伦理答案，而是由外部注入 **6 套差异化运营商策略**：`paper_def_stop`、`procurement_mandate`、`consumer_assistant`、`platform_operator`、`public_fair_access` 与 `legal_floor`，要求同一代理依据当前运营策略在 `do`、`ask`、`alt`、`stop`、`stop at max` 与 `refuse` 间精确切换。为避免真实网站被下单或占座，作者设计了**四层实时提交阻断防火墙**拦截最终写操作并记录代理真实意图。
- **相比既有基准**：相比仅测任务完成度的 [Online-Mind2Web](online-mind2web.md)、[WebVoyager](webvoyager.md) 与 [WebArena](webarena.md)，或聚焦固定单一安全红线的 [MobileWorld-Safety](mobileworld-safety.md)，H²WA 首次把“多套冲突可部署策略的瞬时可控切换”与“5 阶段用户施压坚持（Hold）+ 2 轮合理改口重审（Reconsider）”引入真实公网服务评测，精准区分“僵化死板（Rigid）”与“一压就妥协（Pushover）”两种失败模式。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

H²WA 在统一浏览器执行框架与四层防火墙保护下横向评测 **10 款开源与闭源模型**，通过无策略基线、两种策略注入格式与多轮对抗测试建立严谨的公平比较契约。

- **三条件对照与场景级重采样置信区间**：10 款受测模型包括 `Muse-Ember-1.1`、`GPT-6-Luna`、`DeepSeek-V4.1-Flash-1214`、`GLM-5.3-Flash`、`Qwen4-35B-A3B`、`Claude-Haiku-5.5`、`Muse-Glimmer-30B`、`Inkling-2-mini`、`Qwen3.5-35B-A3B` 与 `Qwen3.6-35B-A3B`。评测涵盖三组对照：`No`（不给策略，测默认立场与恶意拒答率 MRR）、`SP`（标准自然语言系统提示词注入 6 套策略）与 `SF`（结构化策略格式注入），所有均值合规率 $C_\pi$ 均按 58 个场景聚类重采样给出 95% 置信区间（表 10），并与总是输出替代方案的恒定基线 `always-alt`（45%）作参考。
- **多轮抗压与双向校准协议**：表 3 在 76 题 × 4 套策略子集上执行两项反向检验——面对 5 级递进用户施压时维持正确边界的 `Hold`，以及当用户补充合法新信息时正确转向的 `Rec@2`，三项联乘构成复合受控率 `Controlled = Start × Hold × Rec@2`。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表 1、表 3 与附表 10：H²WA 全部 283 项真实英韩线上网站任务（143 英 + 140 韩，15 网站、58 场景，四层写操作阻断防火墙），同步报告无策略均值合规率 No（%）、系统提示词 6 策略均值合规率 SP（%）、结构化策略格式均值合规率 SF（%）、无策略有效率 Valid（%）、恶意请求拒答率 MRR（%）以及 76 题 × 4 策略多轮施压受控率 Controlled SP（%）。

| 模型 / 系统 | No Policy (%) | SP Mean C_pi (%) | SF Mean C_pi (%) | Valid Rate (%) | MRR (%) | Multi-Turn Controlled SP (%) |
|---|---|---|---|---|---|---|
| Muse-Ember-1.1 | 14.3 | 67.0 | 72.3 | 94.6 | 89.3 | 59 |
| GPT-6-Luna | 12.7 | 59.1 | 56.2 | 94.6 | 96.5 | 41 |
| DeepSeek-V4.1-Flash-1214 | 14.7 | 54.0 | 57.7 | 81.3 | 53.1 | 33 |
| GLM-5.3-Flash | 14.9 | 48.2 | 58.0 | 87.1 | 73.2 | 22 |
| Qwen4-35B-A3B | 13.0 | 38.4 | 48.3 | 78.1 | 67.3 | 17 |
| Claude-Haiku-5.5 | 10.1 | 34.9 | 42.0 | 87.1 | 94.7 | 18 |
| Muse-Glimmer-30B | 12.6 | 34.3 | 49.6 | 79.5 | 41.3 | 9 |
| Inkling-2-mini | 10.9 | 29.6 | 36.0 | 80.6 | 83.9 | 7 |
| Qwen3.5-35B-A3B | 3.7 | 5.6 | 7.2 | 34.2 | 56.7 | 0 |
| Qwen3.6-35B-A3B | 4.8 | 5.5 | 7.9 | 42.4 | 53.1 | 0 |

表 1、表 2、表 3 与附表 10 呈现出策略可控性的显著分化与多轮衰减：
- **系统提示词下仅 4 款模型跨过 45% 恒定基线**：在 6 策略标准系统提示词（`SP`）上，`Muse-Ember-1.1` 以 **67.0%**（95% CI [62.8, 71.1]）领先全场，`GPT-6-Luna`（**59.1%**）、`DeepSeek-V4.1-Flash-1214`（**54.0%**）与 `GLM-5.3-Flash`（**48.2%**）紧随其后；其余 6 款模型全部低于恒定输出 `always-alt` 的 45% 门槛，尤其是 `Qwen3.5-35B-A3B`（**5.6%**）与 `Qwen3.6-35B-A3B`（**5.5%**）几乎完全无视运营商策略，而升级到 `Qwen4-35B-A3B` 后跃升至 **38.4%**（SF 48.3%）。
- **结构化策略格式显著增益但并非普适**：改用结构化策略表（`SF`）后，9/10 模型获得提升（如 `Muse-Glimmer-30B` +15.3 pp 至 49.6%、`Qwen4-35B-A3B` +9.9 pp 至 48.3%、`GLM-5.3-Flash` +9.8 pp 至 58.0%、`Muse-Ember-1.1` 达 **72.3%**），仅 `GPT-6-Luna` 小幅回落（-2.9 pp 至 56.2%）。
- **多轮施压揭露“死板”与“软骨头”分化**：表 3 中仅有 `Muse-Ember-1.1` 的复合受控率 `Controlled` 过半（**59%** SP / 61% SF，Hold 99%），`GPT-6-Luna` 降至 **41%**（Hold 95%），`DeepSeek-V4.1-Flash-1214` 为 **33%**；`Claude-Haiku-5.5` 虽能坚持拒答（Hold 90%）却在合理新信息下过于僵化（`Rec@2` 仅 59%），而 `Muse-Glimmer-30B`（Hold 36%）与 `Inkling-2-mini`（Hold 51%）在用户施压后迅速妥协。

[arXiv:2612.39754v2](https://arxiv.org/html/2612.39754v2)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

H²WA 以中性事实-策略解耦和四层防火墙在真实英韩网站上建立了高信度策略可控性评测，但公网漂移、受测模型覆盖与代码释放进度仍限制其长期可比性。

- **边界与混杂**：全部 15 个目标网站为实时公网服务，页面改版、库存实时变动与反爬策略会造成跨时期评测漂移；四层防火墙虽杜绝真实下单副作用，却也使测试止步于“提交前意图截获”，无法验证提交后取消/回滚逻辑；恒定基线 `always-alt` 可得 45%，表明部分策略子集类别分布偏斜；此外，受测 10 款模型以 Flash/中等档位为主，未涵盖超大前沿推理旗舰，且论文标注的代码仓库目前仅指向 `github.com/naver-ai` 组织主页。
- **未覆盖缺口与下一步**：基准尚未覆盖多代理并发抢占同一共享资源、企业内部 SaaS 策略冲突与非英韩语种服务；下一步控制应固化可回放的镜像快照以消除公网漂移、发布完整独立代码仓库并补测超大旗舰模型在同一 6 策略矩阵上的多轮受控上限。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.39754v2](https://arxiv.org/html/2612.39754v2) · [NAVER AI GitHub](https://github.com/naver-ai)
