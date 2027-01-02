# SafeSight Fresh Bug-Fix

<!-- RELEASE-REFERENCE:START -->
> **发布时最佳结果（待核验）** · `基准记录日期：2026-12-28` · [原始来源](https://github.com/safesightanalytics/safesight-agent)<br>
> <sub>尚未核验原始发布版本中可定位到模型、指标和协议的最佳成绩。不以最新榜单、单条基线或后续论文成绩代替；未知不代表零分或原作者未报告。</sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](safesight-fresh-bug-fix.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-coding) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/safesight-fresh-bug-fix.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Coding & SWE Agents · 🔭 前沿 (Frontier) · `2026-12-28` |
| **核心考察** | 能否修好近期出现的缺陷，同时保留原有功能？ |
| **评测维度** | `Issue 修复与补丁` · `调试与缺陷修复` · `多语言代码工程` · `代码与研究仓库` · `执行成功` · `可执行验证` |
| **原始资源** | [💻 代码](https://github.com/safesightanalytics/safesight-agent) · [📦 数据](https://huggingface.co/datasets/safesightanalytics/safesight-fresh-bugfix-leaderboard) · [🏆 榜单](https://huggingface.co/spaces/safesightanalytics/safesight-fresh-bugfix-leaderboard) · [📊 结构化结果 JSON](../data/results/safesight-fresh-bug-fix.json) |
| **相关评测** | [SWE-bench Multilingual](swe-bench-multilingual.md) · [GameSWE](gameswe.md) · [PatchBench](patchbench.md) · [SWE-bench-Live](swe-bench-live.md) |
<!-- BENCHMARK-CARD:END -->

<!-- EVIDENCE:reading:START -->
## 核验范围

已核对所链接的评测协议和报告结果，未独立复跑。 [safesight-agent 0.2.0](https://github.com/safesightanalytics/safesight-agent/blob/2768354872f00739f26eb691f4cf2c95ecf41ad6/docs/leaderboards-report.md)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 任务过程

从真实修复合并前的代码版本出发，定位缺陷并提交补丁。隐藏测试检查问题是否修好，已有测试检查修改有没有破坏其他功能。

和 SWE-bench Live 一样，任务取自近期的真实仓库。每月的题集独立计分。智能体可搜索、编辑和运行命令，到达步数上限后框架自动提交当前改动。评分器移除对测试的修改，加入隐藏测试，要求原本失败的指定测试转为通过，原本通过的测试继续通过。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 评测设置

首期覆盖 25 个仓库和四种语言，修复合并于 12 月 10 至 27 日。参考补丁通过全部 30 题，空补丁一题也未通过。所列模型平均使用 29.93 步，已接近上限。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:results:START -->
## 实验结果

[SafeSight Fresh Bug-Fix (monthly coding)](https://github.com/safesightanalytics/safesight-agent/blob/2768354872f00739f26eb691f4cf2c95ecf41ad6/docs/leaderboards-report.md) · 2026 年 12 月题集共 30 题，每题最多 30 个模型回合，框架版本为 0.2.0。

| 配置 | 解决率（%） |
|---|---:|
| gemini-3.8-flash | 50.0 |
<!-- EVIDENCE:results:END -->

<!-- EVIDENCE:limitations:START -->
## 仍未覆盖的问题

15 个成功案例中有 12 个来自 Go，而 Go 题共 14 道。即使模型保持不变，下个月的语言构成变化也可能改变总分。比较时应固定月份和预算。近期合并只能降低提前见过答案的风险，无法证明训练数据中没有相关代码。
<!-- EVIDENCE:limitations:END -->
