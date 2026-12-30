# TickCUA Boards

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-28` · [Original source](https://arxiv.org/html/2612.44286v1)<br>
> **Qwen3-VL-2B (LoRA) — Timely Both (%): 98.86** (Higher of the two policies in the 512-list panel of Table 7, with 6,074/6,144 pairs.)<br>
> <sub>Table 7, 512 fresh lists, four pairs per list and three fits for 6,144 pairs. At 10 Hz, both first actions must select the correct enabled row within 600 ms of activation. <em>Both policies use the same training lists. TickCUA also receives position, event, identity and memory labels. The live browser test scores report delivery separately.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](tickcua-boards.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-gui) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/tickcua-boards.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Computer-Use & GUI Agents · 🔭 Frontier · `2026-12-28` |
| **Core Focus** | An agent watches a job list and must select the right row within 600 ms of activation in two trials with reversed alerts and identical final screens. |
| **Evaluation Facets** | `Web action execution` · `Visual grounding and element localization` · `Multimodal and GUI` · `Execution success` · `Efficiency and cost` · `Deterministic metric` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.44286v1) · [💻 Code](https://huggingface.co/sungguk/TickCUA-0.2M) · [📦 Data](https://huggingface.co/datasets/sungguk/TickCUA-Boards) · [🌐 Project](https://sunggukcha.github.io/tickcua/) · [📊 Results JSON](../data/results/tickcua-boards.json) |
| **Related Benchmarks** | [ScreenSpot-Efficiency](screenspot-efficiency.en.md) · [IGG](igg.en.md) · [QuickGameBench](quickgamebench.en.md) · [ScreenSpot](screenspot.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/tickcua-boards-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/tickcua-boards-light.svg" />
  <img alt="TickCUA Boards primary-track score comparison chart (Timely Both (%))" src="../assets/charts/tickcua-boards-light.svg" width="100%" />
</picture>

<sub>Timely Both (%) · 2 recorded entries · 2 backbone models · Best recorded: 98.86% (Four-epoch LoRA / Qwen3-VL-2B) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/tickcua-boards.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Sources checked

I checked the protocol, results and limitations in Sections 3–7 and Appendix A against the public dataset and evaluation instructions. The numbers come from the paper. I did not retrain the models or rerun the experiments for this entry.

[arXiv:2612.44286v1](https://arxiv.org/html/2612.44286v1) · [TickCUA Boards (2026-12-30)](https://huggingface.co/datasets/sungguk/TickCUA-Boards) · [TickCUA-0.2M (2026-12-30)](https://huggingface.co/sungguk/TickCUA-0.2M)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## What it measures when alerts reverse

Suppose the instruction is to open the report for the first failure. In the released example `test/00034`, one order requires row 1 (`go-fast`) and the other row 2 (`syntax-test`). The same four alerts appear in reverse order. After sorting, the screens match pixel for pixel and the buttons unlock together. A deterministic policy that sees only the last frame must miss at least one order.

Compared with static grounding in [ScreenSpot-Pro](screenspot-pro.en.md), this task also requires linking a past event to a job that has moved. [QuickGameBench](quickgamebench.en.md) shares the running clock, but this test ends at the first action. Success requires information about order. The score alone cannot identify how the policy stores it.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## What counts as a correct action?

Each synthetic list contains 4–7 jobs. A command picks the first or last failure or success. On each 576 × 352 RGB frame, the agent waits or selects a row. A premature choice, wrong row or timeout fails the trial. The clock includes queued work and inference but excludes capture and dispatch. Points map to the nearest row center vertically. Numeric choices are scored directly.

Both policies use 256 training lists and 36 development lists. The fresh split was generated after the fits were fixed. TickCUA reads a command ID and retains a visual key to match after sorting. Qwen3-VL-2B uses text and changed frames with four epochs of LoRA on wait and row labels. Each layout and seed uses the same H100 or H200 for both policies. The separate 384-list test split is excluded.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Paired results on fresh layouts

[Section 5.3 and Appendix A, Table 7](https://arxiv.org/html/2612.44286v1)

Table 7, 512 fresh lists, four pairs per list and three fits for 6,144 pairs. At 10 Hz, both first actions must select the correct enabled row within 600 ms of activation.

| Policy | Timely pairs | Total pairs | Both (%) |
|---|---:|---:|---:|
| TickCUA | 5,991 | 6,144 | 97.51 |
| Qwen3-VL-2B (LoRA) | 6,074 | 6,144 | 98.86 |

The gap is 1.35 percentage points across the three fits. Each fit reuses the layouts, so the denominator does not represent 6,144 independent layouts. Resampling whole layouts gives the reported 95% interval of 0.52–2.23 points for the gap.
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and the next experiment

Both policies use the same training lists. TickCUA also receives position, event, identity and memory labels. The live browser test scores report delivery separately.

Fixed columns and extra supervision limit what the comparison says about model size. In Section 7 the original policy solved none of the 512 pairs in either of two new applications before refitting. A stronger control would match supervision and action interfaces and reserve unseen column positions and applications before training. The browser demo runs a trained agent. The training repository does not distribute the standalone Table 7 checkpoints.
<!-- EVIDENCE:limitations:END -->

[Paper](https://arxiv.org/abs/2612.44286v1) · [Interactive example](https://sunggukcha.github.io/tickcua/#paperPair)
