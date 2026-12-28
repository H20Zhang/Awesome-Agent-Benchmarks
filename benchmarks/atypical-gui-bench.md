# Atypical-GUI-Bench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-19` · [原始来源](https://arxiv.org/html/2612.32063v1)<br>
> **IntentLoc-GUI-7B (+0.25M) — Overall Grounding Acc (%): 69.3%** (全场最高（同 GUI-Actor 数据对照 66.9%，屏拍达 82.5%）)；**UI-Venus-Ground-7B — Overall Grounding Acc (%): 61.7%** (外部开源 7B 模型最高（UI-Ins-7B 61.6%，GUI-Actor-7B 58.2%）)；**UI-TARS-1.5-7B — Overall Grounding Acc (%): 54.5%** (常见基准强基线在非典型偏移下明显回落（GUI-Owl-7B 仅 43.9%）)<br>
> <sub>附录 L 表 14：Atypical-GUI-Bench 全部 1,000 条非典型视觉偏移样本（6 类真实偏移，7B 规模 10 款模型），Top-1 点落框总体定位准确率（%）。<em>该基准随 IntentLoc 方法论文同发；6 类样本数不均（40–320 条），各外部 7B 模型训练数据规模不同，且尚未评测闭源或 27B+ 大模型。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](atypical-gui-bench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-gui) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/atypical-gui-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Computer-Use & GUI Agents · 🔭 前沿 (Frontier) · `2026-12-19` |
| **核心考察** | 人工策展的 1,000 条真实非典型视觉偏移 GUI 定位鲁棒性基准，覆盖多面板设计、超长截图、设备样机、多窗口分屏、局部裁切与屏拍照片 6 类真实分布偏移，10 款 7B 开源定位模型总体准确率介于 43.9–69.3%。 |
| **评测维度** | `桌面操作系统操控` · `网页交互执行` · `移动端 GUI 操控` · `视觉定位与元素识别` · `动态界面与安全鲁棒` · `多模态与 GUI` · `离线执行轨迹` · `执行成功` · `鲁棒性与安全` · `确定性指标` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.32063v1) · [💻 代码](https://github.com/fansunqi/IntentLoc) · [📦 数据](https://huggingface.co/datasets/fansunqi/Atypical-GUI-Bench) · [🌐 项目](https://intentloc.vercel.app/) · [📊 结构化结果 JSON](../data/results/atypical-gui-bench.json) · [📚 引用 0](https://openalex.org/W7253927495) |
| **相关评测** | [ScreenSpot-Efficiency](screenspot-efficiency.md) · [ClickWise](clickwise.md) · [DuplexGUI](duplexgui.md) · [ScreenSpot](screenspot.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/atypical-gui-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/atypical-gui-bench-light.svg" />
  <img alt="Atypical-GUI-Bench 主轨道成绩对比图（Overall Grounding Accuracy (%)）" src="../assets/charts/atypical-gui-bench-light.svg" width="100%" />
</picture>

<sub>Overall Grounding Accuracy (%) · 13 条已记录结果 · 9 个骨干模型 · 已记录最佳：69.3%（Crosshair Attention (GUI-Actor + 0.25M) / IntentLoc-GUI-7B） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/atypical-gui-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部正文章节（Introduction、Related Work、IntentLoc Crosshair Attention、Atypical-GUI-Bench 构造与表 5 3B 评测、Experiments、Conclusion）与附录 L–M（含表 14 全部 10 款 7B 模型六类拆解与小目标分析），并核验项目主页 intentloc.vercel.app、GitHub 与 HuggingFace 数据集在线可访问；未独立复现实验。

[arXiv:2612.32063v1](https://arxiv.org/html/2612.32063v1) · [Project page](https://intentloc.vercel.app/) · [Official GitHub](https://github.com/fansunqi/IntentLoc) · [HuggingFace Dataset](https://huggingface.co/datasets/fansunqi/Atypical-GUI-Bench)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

Atypical-GUI-Bench 以**真实非典型视觉观测偏移下的 GUI 元素定位鲁棒性**为测量对象，重点破解常规截图定位基准（整洁全屏、标准宽高比、单一活动窗口）已趋于饱和却在真实用户截图与跨端素材上频繁失效的评测盲区。

- **1,000 条人工策展真实偏移样本与六大类别**：与人为叠加高斯噪声或随机旋转的合成扰动不同，Atypical-GUI-Bench 全部 **1,000 条样本**均从真实在野界面截图人工收集、筛选并手工精标目标指令与边界框，系统覆盖六种高频真实视觉偏移：**多面板设计稿**（Multi-panel design，320 条）、**超长滚动截图**（Long screenshot，250 条，极端纵横比）、**设备外框样机**（Device mockup，233 条，界面嵌套于手机/电脑宣传框内）、**多窗口分屏/叠加**（Multi-window or pane，90 条）、**局部界面裁切**（Partial UI view，67 条）与**相机屏拍照片**（Photographed screen，40 条，含透视畸变与摩尔纹反光）。数据集已以开源协议公开发布于 HuggingFace。
- **相比既有基准**：相比标准单屏已饱和（89.4%）的 [ScreenSpot](screenspot.md)、聚焦高分辨率专业软件的 [ScreenSpot-Pro](screenspot-pro.md) 以及专注透明玻璃材质的 [GlassGround](glassground.md)，Atypical-GUI-Bench 专门把真实世界中的非标准构图、极端长宽比、嵌套视口与物理屏拍偏移纳入统一单步定位诊断体系，迫使定位模型从依赖绝对屏幕先验转向真正的语义-视觉对齐。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

Atypical-GUI-Bench 采用统一确定性 Top-1 点落框准确率指标，在 7B 与 3B 两个参数档位上兼顾严格同数据对照与外部主流定位模型横向评测，确保结构化公平比较。

- **严格同骨干同数据消融 + 外部开源 7B 横评**：附录 L 表 14 同步评测 **10 款 7B 规模模型**——其中 `Qwen2.5-VL-7B-Finetuned`（坐标文本 SFT）、`GUI-Actor-7B`（注意力动作头）与 `IntentLoc-GUI-7B (GUI-Actor Data)`（十字准星注意力检测器）三者锁定完全一致的 `Qwen2.5-VL-7B` 骨干与 `GUI-Actor` 训练集，实现纯粹架构受控对比；其余 7 款则纳入 `UI-Venus-Ground-7B`、`UI-Ins-7B`、`JEDI-7B`、`UI-TARS-1.5-7B`、零样本 `Qwen2.5-VL-7B`、`GUI-Owl-7B` 及追加 0.25M 数据的 `IntentLoc-GUI-7B (+0.25M)`，用于刻画当前 7B 定位生态的总体水位。
- **3B 受控对照与类别均衡核查**：正文表 5 在 3B 档位重复同数据受控实验（`Qwen2.5-VL-3B-Finetuned` 39.2% vs. `GUI-Actor-3B` 43.7% vs. `IntentLoc-GUI-3B` 56.1%）；正文亦同步汇报类别等权宏平均（如 `IntentLoc-GUI-7B` GUI-Actor 数据宏平均 69.2% 对比 `GUI-Actor-7B` 58.6%），防止大类占比掩盖小类表现。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

附表 14：Atypical-GUI-Bench 全部 1,000 条人工策展真实非典型视觉偏移截图（Device mockup 233、Long screenshot 250、Multi-panel design 320、Multi-window 90、Partial UI 67、Photographed screen 40），报告 10 款 7B 规模模型在六类偏移与全集上的 Top-1 点落框定位准确率（%）。

| 模型 / 系统 | Device Mockup (%) | Long Screenshot (%) | Multi-Panel (%) | Multi-Window (%) | Partial UI (%) | Photographed (%) | Overall (%) |
|---|---|---|---|---|---|---|---|
| IntentLoc-GUI-7B (+0.25M) | 70.0 | 67.2 | 66.6 | 74.4 | 73.1 | 82.5 | 69.3 |
| IntentLoc-GUI-7B (GUI-Actor Data) | 65.2 | 62.4 | 67.8 | 71.1 | 76.1 | 72.5 | 66.9 |
| UI-Venus-Ground-7B | 64.8 | 61.2 | 63.1 | 51.1 | 64.2 | 55.0 | 61.7 |
| UI-Ins-7B | 61.4 | 58.4 | 64.7 | 56.7 | 61.2 | 70.0 | 61.6 |
| GUI-Actor-7B | 54.1 | 55.2 | 61.3 | 62.2 | 68.7 | 50.0 | 58.2 |
| JEDI-7B | 59.2 | 55.6 | 60.3 | 51.1 | 55.2 | 52.5 | 57.4 |
| Qwen2.5-VL-7B-Finetuned | 56.7 | 51.6 | 59.7 | 50.0 | 53.7 | 62.5 | 55.8 |
| UI-TARS-1.5-7B | 52.8 | 58.4 | 53.4 | 51.1 | 62.7 | 42.5 | 54.5 |
| Qwen2.5-VL-7B | 49.4 | 44.8 | 52.2 | 35.6 | 53.7 | 40.0 | 47.8 |
| GUI-Owl-7B | 49.8 | 39.6 | 43.1 | 43.3 | 43.3 | 45.0 | 43.9 |

附表 14 与正文表 5 清晰展现了非典型视觉偏移对主流定位模型的冲击与注意力机制的优势：
- **常规强基线在真实偏移下集体回落**：在 ScreenSpot v1 已突破 80–90% 的生态中，8 款外部/基线 7B 模型在 Atypical-GUI-Bench 全集上仅得 **43.9%–61.7%**——外部最优为 `UI-Venus-Ground-7B`（**61.7%**）与 `UI-Ins-7B`（**61.6%**），`GUI-Actor-7B` 跌至 **58.2%**，`JEDI-7B` 为 **57.4%**，`UI-TARS-1.5-7B` 仅 **54.5%**，`GUI-Owl-7B` 低至 **43.9%**。
- **同数据受控对比显示非文本坐标定位更具偏移鲁棒性**：在锁定相同 `Qwen2.5-VL-7B` 骨干与 `GUI-Actor` 数据下，`IntentLoc-GUI-7B` 达到 **66.9%**，比文本坐标微调的 `Qwen2.5-VL-7B-Finetuned`（55.8%）高出 **+11.1 pp**、比 `GUI-Actor-7B`（58.2%）高出 **+8.7 pp**，并在多窗口分屏（71.1%，+21.1 pp）与局部裁切（76.1%，+22.4 pp）两类构图偏移上优势最大；追加 0.25M 数据后总分升至 **69.3%**（屏拍达 **82.5%**）。
- **3B 尺度规律一致且长截图仍为硬骨头**：表 5 中 `IntentLoc-GUI-3B`（56.1%）同样大幅领先同数据 `GUI-Actor-3B`（43.7%）与 `Qwen2.5-VL-3B-Finetuned`（39.2%）；横向看六类偏移，超长滚动截图（`Long screenshot`，最高 67.2%，多数外部模型 39.6–61.2%）与多面板设计（`Multi-panel`，最高 67.8%）依然是全员最难攻克的两大类别。

[arXiv:2612.32063v1](https://arxiv.org/html/2612.32063v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

Atypical-GUI-Bench 以 1,000 条真实人工策展非典型截图填补了 GUI 定位分布外鲁棒性评测的关键缺口，但单步静态定位形态、类目不均衡与方法同发背景界定了其结论边界。

- **边界与混杂**：数据集随 `IntentLoc` 方法论文同发，尽管提供了严格同数据对照并开源全部数据，仍需第三方独立复现与榜单验证以消除同源设计偏好；六大类别的样本量差异较大（`Photographed screen` 仅 40 条、`Partial UI` 67 条，而 `Multi-panel` 达 320 条），微平均受大类主导；外部 7B 模型的预训练与指令数据规模并不一致；且全量评测目前仅覆盖 3B/7B 开源权重模型，尚未纳入 27B–72B 专业定位模型（如 KV-Ground-V2）及闭源前沿 VLM。
- **未覆盖缺口与下一步**：基准限于单步静态点定位，未检验在真实多步任务执行中遭遇弹窗遮挡、动态缩放或跨屏拖动时的连续恢复能力，也未覆盖拒绝点击（目标不存在于当前局部裁切图中）测试；下一步控制应扩充屏拍与局部裁切样本量、同步汇报类别宏平均、补测 27B+ 开源与闭源前沿模型，并加入“目标不可见应拒答/滚动”的负样本控制。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.32063v1](https://arxiv.org/html/2612.32063v1) · [Project page](https://intentloc.vercel.app/) · [Official GitHub](https://github.com/fansunqi/IntentLoc) · [HuggingFace Dataset](https://huggingface.co/datasets/fansunqi/Atypical-GUI-Bench)
