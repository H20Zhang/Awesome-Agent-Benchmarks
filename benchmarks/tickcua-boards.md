# TickCUA Boards

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-28` · [原始来源](https://arxiv.org/html/2612.44286v1)<br>
> **Qwen3-VL-2B (LoRA) — Timely Both (%): 98.86** (表 7 的 512 个新列表中，两个模型里较高的结果，6,074/6,144 对。)<br>
> <sub>表 7 的 512 个新列表，每个列表 4 对试验，3 次拟合共 6,144 对。以 10 Hz 播放，两次首次动作都必须在按钮激活后 600 毫秒内选对已启用的行。<em>两者使用相同的训练列表。TickCUA 另有位置、事件、身份和记忆监督。此处比较行选择，浏览器实际打开报告的试验另计。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](tickcua-boards.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-gui) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/tickcua-boards.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Computer-Use & GUI Agents · 🔭 前沿 (Frontier) · `2026-12-28` |
| **核心考察** | 给出一条指令和一串任务列表画面，要求在告警顺序相反、最终画面相同的两次试验中，都于按钮激活后 600 毫秒内选对行。 |
| **评测维度** | `网页交互执行` · `视觉定位与元素识别` · `多模态与 GUI` · `执行成功` · `效率与成本` · `确定性指标` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.44286v1) · [💻 代码](https://huggingface.co/sungguk/TickCUA-0.2M) · [📦 数据](https://huggingface.co/datasets/sungguk/TickCUA-Boards) · [🌐 项目](https://sunggukcha.github.io/tickcua/) · [📊 结构化结果 JSON](../data/results/tickcua-boards.json) |
| **相关评测** | [ScreenSpot-Efficiency](screenspot-efficiency.md) · [IGG](igg.md) · [QuickGameBench](quickgamebench.md) · [ScreenSpot](screenspot.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/tickcua-boards-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/tickcua-boards-light.svg" />
  <img alt="TickCUA Boards 主轨道成绩对比图（Timely Both (%)）" src="../assets/charts/tickcua-boards-light.svg" width="100%" />
</picture>

<sub>Timely Both (%) · 2 条已记录结果 · 2 个骨干模型 · 已记录最佳：98.86%（Four-epoch LoRA / Qwen3-VL-2B） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/tickcua-boards.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 核验范围

核对了第 3–7 节、附录 A、数据卡及公开的评测流程。这里记录论文报告的结果，未重新训练模型或独立重跑试验。

[arXiv:2612.44286v1](https://arxiv.org/html/2612.44286v1) · [TickCUA Boards (2026-12-30)](https://huggingface.co/datasets/sungguk/TickCUA-Boards) · [TickCUA-0.2M (2026-12-30)](https://huggingface.co/sungguk/TickCUA-0.2M)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与告警顺序

指令要求打开最先失败的任务报告。以公开样例 `test/00034` 为例，第一次播放应选第 1 行的 `go-fast`，倒放四次告警的出现顺序后应选第 2 行的 `syntax-test`。两次排序后的画面完全相同，按钮同时解锁。只看最后一帧的确定性策略必然至少错一次。

与 [ScreenSpot-Pro](screenspot-pro.md) 的静态定位任务相比，这里还要记住先前发生的事件及其对应的任务身份。与 [QuickGameBench](quickgamebench.md) 的连续控制相比，每次试验只允许一次决定。成功需要利用先后顺序，但仅靠得分无法判定模型如何存储信息。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 试验过程和计分

每个合成列表有 4–7 个任务。指令指定最先或最后失败或成功的任务。智能体依次接收 576 × 352 的 RGB 帧，可以等待或选行。过早选择、选错行或超时均算失败。计时包括排队与推理，不含屏幕采集和点击派发。坐标映射到纵向距离最近的行中心，数字输出直接按行号计分。

两种策略都用 256 个训练列表，经 36 个开发列表选择设置。固定模型后再生成 fresh 划分。TickCUA 读取指令编号，用视觉特征记住目标并在排序后匹配。Qwen3-VL-2B 读取文本和变化帧，使用等待与行号标签做 4 轮 LoRA 微调。同一布局和种子在同一块 H100 或 H200 上比较。另有 384 个 test 列表，未合并计分。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 新列表上的配对结果

[Section 5.3 and Appendix A, Table 7](https://arxiv.org/html/2612.44286v1)

表 7 的 512 个新列表，每个列表 4 对试验，3 次拟合共 6,144 对。以 10 Hz 播放，两次首次动作都必须在按钮激活后 600 毫秒内选对已启用的行。

| 策略 | 及时成功对数 | 总对数 | Both (%) |
|---|---:|---:|---:|
| TickCUA | 5,991 | 6,144 | 97.51 |
| Qwen3-VL-2B (LoRA) | 6,074 | 6,144 | 98.86 |

用 3 个种子汇总的差距是 1.35 个百分点。每个种子都重用同一批布局，因此 6,144 对并非 6,144 个独立布局。文中按布局重采样，给出差距的 95% 区间为 0.52–2.23 个百分点。
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步对照

两者使用相同的训练列表。TickCUA 另有位置、事件、身份和记忆监督。此处比较行选择，浏览器实际打开报告的试验另计。

固定列位置和额外监督限制了对模型规模的推断。第 7 节中，原模型在两个新应用各 512 对上都未成功，重新训练才恢复性能。若要判断模型大小的影响，应统一监督和动作接口，并在训练前留出不同列位置和应用。浏览器演示可直接运行，公开训练代码未附表 7 所用的独立检查点。
<!-- EVIDENCE:limitations:END -->

[论文](https://arxiv.org/abs/2612.44286v1) · [交互演示](https://sunggukcha.github.io/tickcua/#paperPair)
