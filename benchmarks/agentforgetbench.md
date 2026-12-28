# AgentForgetBench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-20` · [原始来源](https://arxiv.org/html/2612.33038v1)<br>
> **Mem0 1.0.11 (Default) · Muse Spark 1.3 — Step-3 Clean Update (%): 83.3%** (3 款编辑模型默认提示最高（GLM-5.3 Flash 41.7%、Qwen3.5-9B 8.3%；追加 Fact 规则升至 100%/70%/16.7%）)；**Lossless Rewrite (Dense 768-d) — Sibling Recall@5 (%): 27.6%** (OFF 摘要压缩（θ=24，616 同胞题）无损改写稠密检索最高（BM25 68.3%，对比未压缩 100.0%）)<br>
> <sub>表 4：Mem0 1.0.11 60 份 16 事实档案 × 3 轮密集更新默认提示第 3 步净更新率（%），并附表 3 OFF 无损压缩（θ=24）稠密同胞 Recall@5 对照。<em>Mem0 密集测试未设长度匹配中性提示臂，部署存储映射面板仅 56 例且 Graphiti 快照恢复失败，自然流混合比例受特定记录编码影响。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](agentforgetbench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-memory) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/agentforgetbench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Agent Memory · 🔭 前沿 (Frontier) · `2026-12-20` |
| **核心考察** | 专门解耦遗忘策略与删除粒度（对象、事件、关联组）的代理记忆基准，横跨 Lichess、Open Food Facts（含摘要压缩）、Pokémon Showdown、1,690 次合成世界与 Graphiti/MemMachine/Mem0 审计，将过期目标清除与有效同胞附带误删拆开衡量。 |
| **评测维度** | `状态更新` · `结构化记忆` · `权限与治理` · `生命周期完整性` · `对话与长期历史` · `数据库与表格` · `多源与异构数据` · `回答质量` · `检索质量` · `鲁棒性与安全` · `确定性指标` · `可执行验证` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.33038v1) · [💻 代码](https://github.com/QCLyu/agentforgetbench) · [📊 结构化结果 JSON](../data/results/agentforgetbench.json) · [📚 引用 1](https://openalex.org/W7253997123) |
| **相关评测** | [HEAMS](heams.md) · [CoMem](comem.md) · [Auth2State](auth2state.md) · [Revision-Ready Memory](revision-ready-memory.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/agentforgetbench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/agentforgetbench-light.svg" />
  <img alt="AgentForgetBench 主轨道成绩对比图（Step-3 Clean Update (%)）" src="../assets/charts/agentforgetbench-light.svg" width="100%" />
</picture>

<sub>Step-3 Clean Update (%) · 12 条已记录结果 · 3 个骨干模型 · 已记录最佳：83.3%（Mem0 1.0.11 (Default) / Muse Spark） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/agentforgetbench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部正文（Introduction、Related work、AgentForgetBench、Benchmarks and setup、Results、Discussion and conclusion 与 Limitations）及附录 A–G（含多源规模表 1、自然流与合成世界主表 2、摘要压缩检索表 3、Mem0 多轮密集编辑表 4、商用删除 API 对比表 5 及指标定义表 6），并核验官方 GitHub 仓库在线可访问（HTTP 200）；未独立复现实验。

[arXiv:2612.33038v1](https://arxiv.org/html/2612.33038v1) · [Official GitHub](https://github.com/QCLyu/agentforgetbench)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

AgentForgetBench 以**代理记忆遗忘中的删除粒度（deletion granularity）与附带损害权衡**为测量对象，通过固定遗忘策略提议并系统改变执行粒度（`object` 单条事实、`event` 单次事件/消息、`association` 关联组/文件），分离测定过期目标清除、有效同胞留存（valid sibling retention）与附带误删（collateral erasure）。

- **三类数据面板与多源真值构造**：基准整合并开放三类评测面板（表 1）：(1) **自然事件流**——前瞻性 `Lichess` 棋局重放（200 局、598 题含 398 目标与 200 同胞，67.6% 步法为混合粒度）、回溯性 `Open Food Facts (OFF)` 营养成分修订流（109 账号、750 次持久修订，外加阈值 θ ∈ {12, 24, 48} 的确定性无损摘要压缩面板）与 `Pokémon Showdown` 规则禁令流（27 主案例/54 总案例）；(2) **真实部署存储审计**——`Graphiti 0.29.3`（56 条 ConvoMem 映射更新，28.6% 单事件支撑有效事实）、`MemMachine 0.3.9`（56 对配对案例，隔离源事件删除 vs. 派生语义特征删除）与 `Mem0 1.0.11` 预注册编辑模型评测（154 单更新 + 60 份 16 事实档案 × 3 轮密集编辑）；(3) **程序化合成世界**——169 套配置 × 10 种子（1,690 次 2,000 步运行，覆盖局部更新 `Factual` 与区域重映射 `Region remap`）。
- **相比既有基准**：相比仅在单一固定粒度上检验目标新鲜度或事后回答准确率的 [LongMemEval](longmemeval.md)、[MemoryAgentBench](memoryagentbench.md) 与 [MemProbe](memprobe.md)，AgentForgetBench 首次以统一执行器交叉运行“遗忘策略 × 删除粒度”组合（公式 2），证明只评过期目标会系统性掩盖 57–99 个百分点的有效同胞毁损，并首次在无损摘要改写与多轮 LLM 记忆编辑下定量测出检索退化与级联错改。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

AgentForgetBench 采用三套独立执行框架，并显式区分前瞻/预注册检验与探索性分析，以独立聚类自举（按棋局、账号、提交或种子聚类）报告 95% 置信区间。

- **受控执行器与跨模型覆盖**：在自然流和合成世界中，共享执行器按来源顺序写入记录、由策略提出删除集并在选定粒度上执行，随后在新会话中通过 Top-5 BM25（压缩面板追加 TF-IDF 与 768 维 `nomic-embed-text` 稠密检索）向独立回答模型（`GLM-5.3 Flash`、`Muse Spark 1.3`、`Qwen3.5-9B`，以及合成世界的无 LLM 固定规则回答器）提问，并附无记忆（Lichess <14%、OFF ≤0.6%）与精确状态对照（100%）。弃权计为准确率错误但不计为过时动作，杜绝清空记忆刷分。
- **部署存储与 Mem0 预注册协议**：`MemMachine` 在快照恢复下配对比较“仅删源事件”与“直接删派生特征”（`Graphiti` 因快照恢复失败仅报告入库混合率）；`Mem0` 评测针对不支持删除的 2.x 改用 `Mem0 1.0.11`，对三款编辑模型统一比较默认提示、显式事实级保留规则（要求仅更新变化事实并保持未改同胞不变）与整条删除规则，并由固定 `Qwen3.5-9B` 回答器评测 180 目标题与 780 同胞题。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表 4：Mem0 1.0.11 单次更新（154 例：94 Open Food Facts + 60 合成）与密集三轮更新压力测试（60 份 16 事实档案 × 3 轮顺序编辑 = 180 目标题与 780 同胞题，固定 Qwen 3.5 9B 回答器），对比默认提示（Default）、显式事实级保留规则（Fact）与整条删除规则（Whole）在三款编辑模型上的净更新率与目标/同胞准确率（%）。

| 配置（模型与规则） | Single Clean (%) | Dense Step 1 (%) | Dense Step 2 (%) | Dense Step 3 (%) | Target Acc (%) | Sibling Acc (%) |
|---|---|---|---|---|---|---|
| Muse Spark 1.3 (Fact) | 89 | 100 | 100 | 100.0 | 100.0 | 99.6 |
| Muse Spark 1.3 (Default) | 86 | 95 | 88 | 83.3 | 97.2 | 99.6 |
| GLM-5.3 Flash (Fact) | 97 | 88 | 78 | 70.0 | 96.7 | 99.7 |
| GLM-5.3 Flash (Default) | 97 | 83 | 60 | 41.7 | 91.1 | 99.4 |
| GLM-5.3 Flash (Whole) | 77 | 53 | 28 | 20.0 | 87.2 | 44.4 |
| Qwen3.5-9B (Fact) | 94 | 62 | 32 | 16.7 | 70.0 | 99.2 |
| Qwen3.5-9B (Whole) | 86 | 53 | 27 | 11.7 | 71.7 | 81.3 |
| Qwen3.5-9B (Default) | 70 | 48 | 20 | 8.3 | 60.0 | 99.4 |
| Muse Spark 1.3 (Whole) | 8 | 7 | 0 | 0.0 | 97.8 | 0.0 |

基准的四个核心面板共同暴露了当前代理记忆遗忘机制的深层未饱和瓶颈：(1) **Mem0 多轮密集编辑崩溃**（表 4）：在 16 事实档案连续 3 轮更新中，默认提示下净更新率逐轮崩塌——`Qwen3.5-9B` 跌至 **8.3%**、`GLM-5.3 Flash` 跌至 **41.7%**、`Muse Spark 1.3` 跌至 **83.3%**；追加显式事实保留规则后可显著抬升至 16.7% / 70.0% / 100.0% 并保持 >99% 同胞准确，而整条删除规则在 `Muse Spark 1.3` 上使同胞准确率归零（0.0%）。(2) **粗粒度删除隐藏灾难性同胞损失**（表 2a）：在 `Lichess` 与 `OFF` 上，对象级与事件级删除的目标准确率几乎持平（95.2%–100%），但事件级删除使有效同胞准确率在 Lichess 上暴跌至 **29.0%–34.0%**（降幅 56.5–71.0 pp）、在 OFF 上直接归零至 **0.0%–0.8%**。(3) **无损摘要改写仍无法恢复检索**（表 3，OFF θ=24）：即使确定性无损改写保留 100% 有效同胞，BM25 同胞 Recall@5 仍从 100% 降至 **68.3%**（读者准确率仅 61.6%），768 维 `nomic-embed-text` 稠密检索更骤降至 **27.6%**。(4) **派生记忆脱耦**（§5.4）：在 `MemMachine` 上删除源事件未能移除 69 条过时派生特征中的任何一条（准确率仅 25.0%），直接删除派生特征才将准确率提至 **41.1%**。

[arXiv:2612.33038v1](https://arxiv.org/html/2612.33038v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

AgentForgetBench 首次形式化并实证分离了遗忘策略与删除粒度，但特定记录编码假设、有限的部署存储样本量以及缺少中性提示对照构成了核心限制。

- **边界与混杂**：自然流数据全为英文且依赖作者选定的存储编码（例如将 Lichess 棋步拆为方格记录，不同表示会改变混合粒度比例）；OFF 仅含 23 个生产商账号且修订代表目录变动而非经验证的真实商品变更，Showdown（27 主案例）与部署存储面板（Graphiti/MemMachine 各 56 映射案例）规模偏小。Graphiti 因快照恢复失败仅提供事后混合率审计，MemMachine 缺少“不删除”基线且依赖人工裁决映射（映射器间集合 F1 仅 0.298）；Mem0 密集测试未设置长度匹配的中性提示臂，因此无法完全剥离规则语义与提示加长效应；核心执行循环以 BM25 为主、未接入多步规划代理，且托管闭源模型缺少固定版本摘要、公开数据存在潜在训练暴露。
- **未覆盖缺口与下一步**：基准当前聚焦现态查询（current-state）而非历史时态查询（historical-state），未评测多模态遗忘、跨用户权限边界或端到端写入/重建延迟开销；下一步控制应在 Mem0 密集编辑中补齐中性提示对照、扩展支持事务回滚的新版图记忆与双时态软失效存储，并在更大规模的真实多会话语料上检验自适应粒度选择策略。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.33038v1](https://arxiv.org/html/2612.33038v1) · [GitHub](https://github.com/QCLyu/agentforgetbench)
