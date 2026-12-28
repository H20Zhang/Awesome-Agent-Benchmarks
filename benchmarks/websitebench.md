# WebsiteBench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-23` · [原始来源](https://arxiv.org/html/2612.39766v1)<br>
> **Claude Code · Claude Opus 5.5 (max) — Overall Mc (%): 26.1%** (8 款模型最高（T1 71.2%，T2 21.8%，T3 35.7%，$305.1/站）)；**Codex CLI · GPT-6.1 Sol (max) — Overall Mc (%): 20.2%** (第二名兼高性价比前沿（T2 15.9%，$35.8/站）)<br>
> <sub>表2：70 站全栈黑盒重建（46,916 项确定性隐藏测试，16 小时 Harbor 0.25.0，max 档位），测试池化总分 Overall Mc（%）。<em>本地桩环境与剥离 JS/CSS 网关折中了生产真实性，SSIM ≥ 0.99 阈值对微小排版敏感，且 GPT-6.1 Sol 使用 Codex CLI 其余用 Claude Code。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](websitebench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-coding) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/websitebench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Coding & SWE Agents · 🔭 前沿 (Frontier) · `2026-12-23` |
| **核心考察** | TIGER-AI-Lab 等提出的全栈网站黑盒重建基准：70 个真实风格自托管网站与 46,916 项零 LLM 裁判确定性测试（Playwright + Browser Use 双执行器与 SSIM≥0.99），16 小时预算下 Claude Opus 5.5 以 26.1% 领跑 8 款前沿模型（Browser T2 仅 21.8%）。 |
| **评测维度** | `代码生成与算法` · `仓库级工程与特性` · `测试生成与验证` · `架构重构与审查` · `网页与实时搜索` · `代码与研究仓库` · `多模态与 GUI` · `执行成功` · `轨迹质量` · `效率与成本` · `确定性指标` · `可执行验证` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.39766v1) · [💻 代码](https://github.com/TIGER-AI-Lab/WebsiteBench) · [🌐 项目](https://website-bench.com/) · [📊 结构化结果 JSON](../data/results/websitebench.json) · [📚 引用 1](https://openalex.org/W7254340424) |
| **相关评测** | [ProgramBench Pro](programbench-pro.md) · [SciProgramBench](sciprogrambench.md) · [Spec2Repo](spec2repo.md) · [NL2FullStack](nl2fullstack.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/websitebench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/websitebench-light.svg" />
  <img alt="WebsiteBench 主轨道成绩对比图（Overall Mc (%)）" src="../assets/charts/websitebench-light.svg" width="100%" />
</picture>

<sub>Overall Mc (%) · 16 条已记录结果 · 8 个骨干模型 · 已记录最佳：26.1%（Claude Code (max) / Claude Opus 5.5） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/websitebench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 证据阅读状态

- 状态：`full-text-reviewed`（2026-12-28）
- 说明：已阅读原文全部正文（Introduction、Benchmark Design、Evaluation Protocol、Main Results、Trajectory & Human-Trace Analysis、Limitations、Conclusion）及附录 A–E（含 70 站分类表 1、测试规模表 4、网关访问表 5、运行时契约表 6、实证校验表 9、主榜表 2、探索覆盖表 12–13 及提前终止表 14），并核验项目主页 https://website-bench.com/ 与 GitHub 仓库 https://github.com/TIGER-AI-Lab/WebsiteBench 在线可访问；未独立复现实验。
- 已核验来源：
  - [arXiv:2612.39766v1](https://arxiv.org/html/2612.39766v1)（`arXiv:2612.39766v1`）
  - [WebsiteBench Homepage](https://website-bench.com/)（`Project page`）
  - [TIGER-AI-Lab/WebsiteBench](https://github.com/TIGER-AI-Lab/WebsiteBench)（`Official GitHub`）
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 到底测什么，以及相比前驱基准的增量

**测量对象**：WebsiteBench（TIGER-AI-Lab、UBC、滑铁卢与 CMU 等联合提出）评测编码智能体在 16 小时预算内通过受限浏览器网关主动探索未知参考网站，并离线从零重建完整可运行全栈 Web 应用的能力。语料库包含 70 个专家编写的本地参考网站，横跨 9 个真实消费与 SaaS 领域（电商零售 20、餐饮 11、专业服务 9、内容社区 8、票务娱乐 6、生产力 SaaS 5、旅行户外 5、教育 4、求职 2；20 站审计子集中位 33 个 URL 路径、65 个 API 端点、3,169 行参考源码），配套 `46,916` 项确定性隐藏测试（每站中位 `561.5` 项，范围 `302–2,016`）。

**相比前身基准的演化**：WebArena / VisualWebArena / Mind2Web 仅测“操作现有网站”，Design2Code / Vision2Web / IWR-Bench 从静态截图或录屏出发生成浅层网页，且难以验证重启持久化、多用户权限隔离与报错恢复。WebsiteBench 要求智能体在完全看不到参考站点 JavaScript、CSS、HTML 源码与后端代码的前提下（网关仅返回浏览器动作截图、索引元素状态与允许下载的媒体资源），独立发现隐藏业务流程并交付包含无网 `compile.sh` 与单进程 `executable` 的全栈实现。所有测试完全摒弃 LLM 裁判，分为三层：**T1 Request**（HTTP 接口检查）、**T2 Browser**（L1 单页、L2 跨页状态、L3 重启持久化/多用户/故障恢复，须同时通过确定性 Playwright 与 Browser Use 双执行器且基线归一化视觉相似度 SSIM ≥ `0.99`）与 **T3 System**（运行时与服务契约）。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 实际怎样评测与公平比较协议

**严格确定性隔离协议**：所有试验运行于 Harbor 0.25.0 沙箱（16 小时构建上限，离线重定位编译 20 分钟上限，独立验证器 8 vCPUs / 8 GiB RAM / 8 小时上限，禁用外网并配备本地邮件与支付沙箱）。主实验在 `max` 推理档位评测 8 款模型：`Claude Code 2.1.268` 运行 7 款模型，`Codex CLI` 运行 `GPT-6.1 Sol`。编译/启动失败与空白提交记 0 分并保留在分母中，仅基建故障剔除（各模型有效站数 `67–70` 站）。

**多维实证校准（表 9）**：(1) **Oracle 可复现性**：70 个参考网站经两轮独立全量运行，`46,916` 项测试 `100%` 通过（原始奖励 `1.0`）；(2) **实现不变性与缺陷灵敏度**：在 Confluence 与 Simplify-Jobs 上，4 套更换底层存储/CSS 类名/API 路径的合法等价实现全部 `70/70` 满分通过，而 10 套注入功能、持久化、权限或视觉缺陷的变体导致 `107/107` 定向测试全部失败（视觉缺陷 SSIM 落于 `0.13–0.68`，远低于阈值 `0.99`）；(3) **跨机器稳定性**：18 份提交跨机复评 `7,508/7,510`（`99.97%`）判定一致，SSIM 差异 `< 0.0001`，Playwright 与 Browser Use 在 `1,447/1,447` 项 T2 测试上 `100%` 一致。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 核心量化结果

- 证据来源：[arXiv:2612.39766v1](https://arxiv.org/html/2612.39766v1)（`Table 2; Table 9; Tables 12–14`）
- 实验条件：表2（arXiv:2612.39766v1，70 个本地自托管全栈网站、46,916 项隐藏测试，每站 16 小时探索与构建预算，Harbor 0.25.0 隔离环境，max 推理档位；7 款模型用 Claude Code 2.1.268、GPT-6.1 Sol 用 Codex CLI）：8 款前沿模型在各自有效网站集（67–70 站）上的测试池化总分 Overall Mc（%）、T1 Request / T2 Browser（Playwright + Browser Use 双执行器且 SSIM ≥ 0.99）/ T3 System 三层通过率（%）以及单站平均费用、词元与轮次。

| 模型 | Overall (%) | Request T1 (%) | Browser T2 (%) | System T3 (%) | 单站均价 | 平均词元 | 平均轮次 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.5 | 26.1 | 71.2 | 21.8 | 35.7 | $305.1 | 1,095.6M | 2,234.8 |
| GPT-6.1 Sol | 20.2 | 59.7 | 15.9 | 31.8 | $35.8 | 136.5M | 1,023.1 |
| Claude Opus 5 | 17.1 | 58.8 | 12.9 | 28.8 | $202.0 | 352.6M | 807.8 |
| GLM-5.3-Flash | 14.7 | 42.6 | 11.4 | 26.2 | $4.9 | 154.2M | 565.2 |
| DeepSeek-V4.1-Flash | 13.5 | 39.9 | 9.8 | 29.7 | $4.6 | 133.1M | 583.3 |
| Grok 4.6 | 12.1 | 39.3 | 8.3 | 29.5 | $75.0 | 37.1M | 396.5 |
| Kimi K3 | 10.6 | 41.0 | 6.8 | 25.6 | $36.1 | 83.7M | 574.1 |
| Qwen3.8-Max | 7.3 | 28.7 | 4.1 | 22.8 | $9.6 | 30.3M | 253.5 |

**关键实验发现**：
1. **极端未饱和，状态化交互成为核心瓶颈**：全场最高分 `Claude Opus 5.5` 仅获 `26.1%`（单站平均消耗 `$305.1`、`1.10B` 词元与 `2,235` 轮），第二名 `GPT-6.1 Sol` 仅 `20.2%`（`$35.8`/站），最佳开源权重 `GLM-5.3-Flash` 与 `DeepSeek-V4.1-Flash` 为 `14.7%` 与 `13.5%`（均价不足 `$5`）。所有模型在 T1 HTTP 请求上相对较高（最高 `71.2%`），但在 T2 浏览器状态化交互与视觉检查上断崖下跌至 `4.1%–21.8%`。
2. **即便给定人类探索轨迹，状态逻辑重建仍未攻克**：跨全部 8 款模型，已探索到的状态化工作流在提交代码中仍有 `89.7%`（`6,028/6,723`）失败（Opus 5.5 亦达 `85.3%`）。在 18 站配对实验中为 `Grok 4.6` 提供专家人类完整操作轨迹，虽将编码前工作流暴露中位数从 `40.0%` 推高至 `77.8%`，但无权重站均分仅从 `2.8%` 提升至 `9.8%`（`+7.0 pp`，`p = 0.039`），且主要来自救活零分启动失败站点。
3. **过早自我终止**：尽管预算长达 16 小时，6 款模型中位运行不足 5 小时即自行发出终止信号（`82.4%–100%` 自终止，GLM-5.3-Flash 中位仅 `0.99` 小时）；在 Lowe's 案例中启用强制验证退出钩子后，`Grok 4.6` 耗时从 `1.0` 小时延至 `10.9` 小时，分数由 `0%` 跃升至 `31.2%`。
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 局限、混杂因素与未覆盖缺口

- **结论边界与混杂因素**：(1) 为保证离线可复现，网关剔除了 JavaScript 与 CSS 并在本地桩服务中替换外部依赖，在生产真实性与可控性之间作了折中；(2) 二值视觉检查点要求基线归一化 SSIM ≥ `0.99`，对细微排版偏移高度敏感且不直接度量真实人机可用性；(3) 主指标 `M_c` 按测试条目数加权，测试量大的站点（EveryPlate `2,016` 题）权重远超小站（Hipcamp `302` 题），虽论文附录补充了等权站均配对检验，仍需结合看待；(4) `GPT-6.1 Sol` 使用 Codex CLI 而其余 7 款模型使用 Claude Code，且基础设施异常令部分模型缺失 1–3 个有效站点（`n = 67–70`），每站仅单次运行未测运行间方差。
- **还没有测什么与下一步控制**：基准当前仅支持单进程运行（禁止子进程派生），未覆盖真实分布式微服务、高并发负载与前端富客户端复杂状态机，也未评测多轮重试与代码安全/可维护性。下一步应引入多试次稳定性评测、允许统一脚手架与等效成本对比，并研究在不牺牲确定性的前提下放宽过严像素阈值的语义视觉指标。
<!-- EVIDENCE:limitations:END -->
