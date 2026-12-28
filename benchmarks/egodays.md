# EgoDays

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-19` · [原始来源](https://arxiv.org/html/2612.32646v1)<br>
> **AKS (Offline) · Qwen2.5-VL-7B — Overall MCQ Accuracy (%): 43.4%** (10 套方法最高（Deviation 31.7%，对比 GT evidence 77.7%；32B 骨干达 49.7%）)；**Reservoir (Online) · Qwen2.5-VL-7B — Overall MCQ Accuracy (%): 36.4%** (7 套在线流式方法最高（StreamForest-7B 32.8% Routine 46.9% / Deviation 20.4%）)<br>
> <sub>表 3：EgoDays 全集 1,000 道 4 轮换选择题（固定 Qwen2.5-VL-7B 回答，1 fps 28 天视频流），总准确率（%）。<em>历史由多源片段拼接而成（无跨日手部/物件恒定性与语音），且论文 v1 尚未附公开代码或数据链接。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](egodays.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-memory) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/egodays.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Agent Memory · 🔭 前沿 (Frontier) · `2026-12-19` |
| **核心考察** | 基于可配置环境 EgoSandbox 构建的 28 天日常第一视角视频长期记忆基准（5 位职业人物、498.8 小时 1 fps 视频、1,000 道四轮换单选题），专门检验高频重复日常下的惯例识别与例外偏离检测，最佳方法仅达 43.4%（对比 GT 证据帧 77.7%）。 |
| **评测维度** | `长期召回` · `状态更新` · `多模态记忆` · `用户状态与个性化` · `多源与异构数据` · `离线执行轨迹` · `回答质量` · `检索质量` · `确定性指标` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.32646v1) · [📊 结构化结果 JSON](../data/results/egodays.json) · [📚 引用 0](https://openalex.org/W7254011348) |
| **相关评测** | [LifeTrail](lifetrail.md) · [R²-MobileMemory](r2-mobilememory.md) · [HEAMS](heams.md) · [LongMemEval-V2](longmemeval-v2.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/egodays-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/egodays-light.svg" />
  <img alt="EgoDays 主轨道成绩对比图（Overall MCQ Accuracy (%)）" src="../assets/charts/egodays-light.svg" width="100%" />
</picture>

<sub>Overall MCQ Accuracy (%) · 30 条已记录结果 · 4 个骨干模型 · 已记录最佳：43.4%（AKS (Offline) / Qwen2.5-VL-7B） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/egodays.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部正文（Introduction、Related Work、Towards Everyday Egocentric Assistants、Experiments、Why Do Memory Methods Fail?、Discussion、Conclusion）及附录 A–E（含同类第一视角基准对比表 1、题型模板表 2、10 套方法全集主表 3、4 骨干 VLM 对比表 4、ATUS 职业日程配置表 5–6 及局限性附录 A）；未独立复现实验，原文首版尚未提供公开代码或数据下载链接。

[arXiv:2612.32646v1](https://arxiv.org/html/2612.32646v1)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

EgoDays（基于可配置环境 **EgoSandbox** 构建）以**跨数周高频重复日常第一视角视频流中的长期情景记忆——特别是“识别规律惯例（Routine）”与“检出例外偏离（Deviation）”的双重能力**为测量对象，检验多模态记忆系统在相似日子不断累积后，能否既总结习惯又定位某一天为何与平时不同。

- **EgoSandbox 可控日程合成与 498.8 小时 28 天视频流**：EgoSandbox 以美国时间使用调查（ATUS）真实职业作息为基底，通过可调参数“惯例强度（routine strength）”与“偏离率（deviation rate）”生成多日日程，再从 Ego4D、Ego-Exo4D、NextMe-800、RekaDaily 及 YouTube 第一视角长视频中按空间与时间一致性约束挑选并拼接 1 fps 带时间戳视频。据此构建的 **EgoDays** 覆盖 5 位职业人物（咖啡师、卡车司机、快餐厨师、办公室职员、木匠，偏离率由 0.05 递进至 0.55），每人连续 28 天、总计 **498.8 小时**（均值 99.8 小时/人），并经结构化片段标注（`GPT-6.1-Terra` + `Qwen3-VL-32B-Instruct`，人工核验 97.0% 准确）与规则模板生成 **1,000 道四选一问答**，分为 **Within-day（34.3%）**、**Cross-day（32.8%）**、**Routine（14.3%）** 与 **Deviation（18.6%）** 四大类（36% 需回忆超过一周前的证据），且经 `DeepSeek-V4-Flash` 盲答过滤与全量人工选项审核（97.8% 答案正确并修订所有标记项）。
- **相比既有基准**：相比仅覆盖数分钟至数日固定录制视频且缺乏显式“惯例 vs. 例外偏离”设计的 EgoSchema、HourVideo、EgoLifeQA 与 [RoboLiveMem](robolivemem.md)，以及以图文文档对话为主的 [Beyond Recall](beyond-recall.md) 与 [MemEye](memeye.md)，EgoDays 首次将单人连续时空跨度拉长至 28 天近百小时、显式引入高频重复日常干扰下的 Routine/Deviation 拆解，并提供可复用的日程与偏离率可控生成框架。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

EgoDays 在统一因果流式协议下并行比较离线帧选择与在线流式记忆两大范式共十套系统，并同步提供多骨干 VLM 缩放实验与“证据留存 vs. 证据利用”归因诊断。

- **受控流式协议与十套基线**：每套系统按 1 fps 因果读取 28 天视频流，仅能访问各题预设提问时刻之前的历史。所有非自有训练权重的方法统一使用 `Qwen2.5-VL-7B` 回答，帧输入方法固定上限 64 帧（512×512，约 21K 词元），涵盖 3 套离线方法（`Uniform`、`AKS`、`VideoTree`）与 7 套在线方法（无界描述索引 `EgoRAG`、固定帧缓冲 `SimpleStream` 4 帧 / `FIFO` 64 帧 / `Reservoir` 64 帧、2 GiB 视觉词元压缩 `FluxMem`，以及两套经训练流式模型 `StreamForest-7B` 64 MiB 事件树与 `StreamTTT-4B` 2 GiB KV+快速权重）。为消除选项位置偏差，所有 1,000 题均旋转 4 次选项顺序取平均（随机基线 25%）。
- **多骨干缩放与参照线**：表 3 设置 `No video`（20.7%）与 `GT evidence` 标注证据帧 Oracle（77.7%）界定下限与上限；表 4 在同一帧选择设置下扩展至 `LLaVA-OV-7B`、`InternVL3.5-8B` 与 `Qwen2.5-VL-32B`，证实即便换用 32B 骨干（`AKS` 49.7% 对比 `GT evidence` 82.0%），整体排序不变且与 Oracle 的巨大鸿沟依然稳固。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表 3：EgoDays 全集（5 位职业用户 × 28 天共 498.8 小时 1 fps 合成第一视角视频、1,000 道四选一单选题），所有无自有训练模型的方法固定使用 Qwen2.5-VL-7B 回答（最多 64 帧 512×512），每题经 4 次选项轮换取平均准确率（%，随机猜测 25%）；附 GT evidence 与 No video 参照线。

| 方法 | Within Event (%) | Within Temporal (%) | Cross Single (%) | Cross Multi (%) | Routine (%) | Deviation (%) | Overall (%) |
|---|---|---|---|---|---|---|---|
| AKS | 46.2 | 60.7 | 30.2 | 46.6 | 45.1 | 31.7 | 43.4 |
| VideoTree | 41.7 | 33.7 | 41.8 | 40.4 | 41.8 | 27.3 | 37.4 |
| Uniform | 42.4 | 38.6 | 35.5 | 39.6 | 40.4 | 27.8 | 37.1 |
| Reservoir | 44.5 | 31.5 | 34.3 | 43.9 | 36.0 | 29.4 | 36.4 |
| StreamForest-7B | 40.6 | 24.2 | 25.0 | 43.9 | 46.9 | 20.4 | 32.8 |
| FluxMem | 38.8 | 30.3 | 35.4 | 34.1 | 34.3 | 24.2 | 32.6 |
| FIFO | 33.0 | 25.8 | 31.1 | 31.7 | 30.4 | 28.2 | 29.9 |
| SimpleStream | 32.7 | 23.0 | 35.8 | 29.0 | 29.9 | 26.1 | 29.2 |
| StreamTTT-4B | 32.1 | 24.2 | 18.9 | 39.6 | 30.1 | 24.2 | 28.0 |
| EgoRAG | 31.8 | 18.0 | 29.7 | 18.8 | 30.8 | 21.5 | 24.8 |
| GT evidence (Oracle) | 86.8 | 95.9 | 76.7 | 61.6 | 80.1 | 65.2 | 77.7 |
| No video | 20.0 | 20.4 | 15.4 | 17.8 | 32.0 | 20.2 | 20.7 |

全部十套受测方法均远未饱和，处于显著前沿区间：即便先看到问题再回溯整段 28 天视频的离线最佳方法 `AKS` 也仅达 **43.4%**，远低于提供标注证据帧的 `GT evidence`（**77.7%**）；在线方法中朴素水塘采样 `Reservoir`（**36.4%**）反而超过所有复杂在线压缩与检索架构（`StreamForest-7B` 32.8%、`FluxMem` 32.6%、`StreamTTT-4B` 28.0%、`EgoRAG` 24.8%）。更突出的是**“保留惯例却抹平例外”的剪刀差**：通过合并相似事件节点压缩记忆的 `StreamForest-7B` 在 Routine 上取得全部方法最高的 **46.9%**，却在 Deviation 上跌至最低的 **20.4%**（与无视频盲猜 20.2% 无异）；其余方法在 Deviation 上最高也仅 31.7%（对比 Oracle 65.2%）。第 5 节诊断进一步表明：问题不只在于丢帧（`AKS` 保留了 77% 题目的证据帧，`VideoTree` 保留 56%），而在于即便证据帧已留在记忆中，模型在众多高度相似日期的干扰帧里仍只答对 42%–50%。

[arXiv:2612.32646v1](https://arxiv.org/html/2612.32646v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

EgoDays 首次把 28 天重复日常下的惯例识别与例外检测纳入可控多模态记忆评测，但拼接式视频构造、纯无声选择题口径以及公开资源尚未释放仍是关键边界。

- **边界与混杂**：除办公室职员主要源自单一 NextMe-800 佩戴者外，其余人物的 28 天历史均由不同录制者与公开数据集片段拼接而成，佩戴者手部外观、同伴及餐休闲场景会在片段间跳变，因此无法测试依赖跨日实体/物件持久一致性的记忆（如“昨天钥匙放在哪”）。每日有效视频仅 2.2–6.6 小时（空白时段跳过），日程受限于美国全职工作者 ATUS 分布且偏离类型仅涵盖迟到、换餐厅、跳过爱好、休假与出差五类；每位人物仅固定一组惯例强度与偏离率，未单因素分离人物职业与偏离率效应；题干完全基于模型生成的四字段（活动、主物体、食物、地点）模板选择题，无语音音频流；此外论文 v1 尚未公布 GitHub 代码或数据集下载链接。
- **未覆盖缺口与下一步**：基准尚未覆盖开放式问答、伴随对话语音的视听双模态记忆、跨日持久物体状态追踪以及在线写入延迟/显存吞吐成本；下一步控制应在公开发布 EgoSandbox 与 EgoDays 数据脚本后，在同一人物上单变量扫频惯例强度与偏离率，并引入可区分“日常重复”与“罕见例外”的层次化时间索引与跨日物体追踪任务。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.32646v1](https://arxiv.org/html/2612.32646v1)
