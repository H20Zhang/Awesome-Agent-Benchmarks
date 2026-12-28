# Atypical-GUI-Bench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-19` · [Original source](https://arxiv.org/html/2612.32063v1)<br>
> **IntentLoc-GUI-7B (+0.25M) — Overall Grounding Acc (%): 69.3%** (overall best (66.9% on matched GUI-Actor data; 82.5% photographed)); **UI-Venus-Ground-7B — Overall Grounding Acc (%): 61.7%** (best external open 7B model (UI-Ins-7B 61.6%, GUI-Actor-7B 58.2%)); **UI-TARS-1.5-7B — Overall Grounding Acc (%): 54.5%** (strong standard grounder drops under atypical shifts (GUI-Owl-7B 43.9%))<br>
> <sub>Appendix L Table 14: Full Atypical-GUI-Bench 1,000 real-world atypical observation-shift screenshots (6 categories, 10 7B models), Top-1 point-in-bbox overall grounding accuracy (%). <em>Co-released with the IntentLoc method paper; category sizes range from 40 to 320, external 7B models differ in training data scale, and closed/27B+ models are not yet tested.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](atypical-gui-bench.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-gui) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/atypical-gui-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Computer-Use & GUI Agents · 🔭 Frontier · `2026-12-19` |
| **Core Focus** | Manually curated 1,000-example GUI grounding robustness benchmark capturing 6 naturally occurring in-the-wild visual observation shifts (multi-panel design, long screenshots, device mockups, multi-window panes, partial UI crops, photographed screens), where 10 open 7B grounding models score 43.9%-69.3%. |
| **Evaluation Facets** | `Desktop OS control` · `Web action execution` · `Mobile GUI control` · `Visual grounding and element localization` · `Dynamic UI and safety robustness` · `Multimodal and GUI` · `Offline execution traces` · `Execution success` · `Robustness and safety` · `Deterministic metric` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.32063v1) · [💻 Code](https://github.com/fansunqi/IntentLoc) · [📦 Data](https://huggingface.co/datasets/fansunqi/Atypical-GUI-Bench) · [🌐 Project](https://intentloc.vercel.app/) · [📊 Results JSON](../data/results/atypical-gui-bench.json) · [📚 Citations: 0](https://openalex.org/W7253927495) |
| **Related Benchmarks** | [ScreenSpot-Efficiency](screenspot-efficiency.en.md) · [ClickWise](clickwise.en.md) · [DuplexGUI](duplexgui.en.md) · [ScreenSpot](screenspot.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/atypical-gui-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/atypical-gui-bench-light.svg" />
  <img alt="Atypical-GUI-Bench primary-track score comparison chart (Overall Grounding Accuracy (%))" src="../assets/charts/atypical-gui-bench-light.svg" width="100%" />
</picture>

<sub>Overall Grounding Accuracy (%) · 13 recorded entries · 9 backbone models · Best recorded: 69.3% (Crosshair Attention (GUI-Actor + 0.25M) / IntentLoc-GUI-7B) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/atypical-gui-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all main sections (Introduction, Related Work, IntentLoc Crosshair Attention, Atypical-GUI-Bench curation and 3B Table 5, Experiments, Conclusion) and Appendices L–M (including Table 14 across all 10 7B models and small-target analysis) of arXiv:2612.32063v1, and verified intentloc.vercel.app, GitHub, and the HuggingFace dataset are accessible online. No independent experiment reproduction.

[arXiv:2612.32063v1](https://arxiv.org/html/2612.32063v1) · [Project page](https://intentloc.vercel.app/) · [Official GitHub](https://github.com/fansunqi/IntentLoc) · [HuggingFace Dataset](https://huggingface.co/datasets/fansunqi/Atypical-GUI-Bench)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

Atypical-GUI-Bench defines **GUI visual grounding robustness under naturally occurring atypical observation shifts** as its measurement object, targeting the realism gap left by clean, full-screen, standard-aspect-ratio grounding datasets.

- **1,000 manually curated in-the-wild shift examples across 6 categories:** Rather than applying synthetic image corruptions, the authors manually collect, filter, and annotate **1,000 real-world atypical screenshots** spanning six recurring observation shifts: **Multi-panel design** (320), **Long screenshot** (250, extreme aspect ratios), **Device mockup** (233, screens nested inside hardware bezels/frames), **Multi-window or pane** (90, overlapping/tiled desktop layouts), **Partial UI view** (67, cropped sub-regions), and **Photographed screen** (40, camera perspective, glare, and moiré). The dataset is openly released on HuggingFace under permissive licensing.
- **Compared to prior benchmarks:** Complementary to saturated standard-screen [ScreenSpot](screenspot.en.md) (89.4%), high-resolution desktop [ScreenSpot-Pro](screenspot-pro.en.md), and translucent-UI [GlassGround](glassground.en.md), Atypical-GUI-Bench isolates real-world framing, aspect-ratio, multi-viewport, and camera-capture distribution shifts that break models overfit to canonical screenshot coordinates.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

Atypical-GUI-Bench evaluates deterministic Top-1 point-in-bounding-box accuracy across both strictly matched-data ablations and a broader 7B ecosystem comparison to enforce fair comparison.

- **Matched-data architectural control + 10-model 7B sweep:** Appendix L Table 14 benchmarks **10 open 7B models**. Three share the exact same `Qwen2.5-VL-7B` backbone and `GUI-Actor` training set—`Qwen2.5-VL-7B-Finetuned` (coordinate SFT), `GUI-Actor-7B` (attention action head), and `IntentLoc-GUI-7B (GUI-Actor Data)` (Crosshair Attention)—enabling clean architectural attribution. Seven additional entries span `UI-Venus-Ground-7B`, `UI-Ins-7B`, `JEDI-7B`, `UI-TARS-1.5-7B`, base `Qwen2.5-VL-7B`, `GUI-Owl-7B`, and `IntentLoc-GUI-7B (+0.25M)`.
- **3B matched control & macro-average checks:** Main Table 5 repeats the matched-data protocol at 3B scale (`Qwen2.5-VL-3B-Finetuned` 39.2%, `GUI-Actor-3B` 43.7%, `IntentLoc-GUI-3B` 56.1%), and the paper cross-checks category-balanced macro averages (e.g., 69.2% vs. 58.6% for matched 7B models) alongside overall micro-average.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Table 14: Full Atypical-GUI-Bench 1,000 manually curated natural observation-shift screenshots (233 Device mockup, 250 Long screenshot, 320 Multi-panel design, 90 Multi-window/pane, 67 Partial UI view, 40 Photographed screen), reporting per-shift and overall Top-1 point-in-bbox accuracy (%) across 10 7B models.

| Model / System | Device Mockup (%) | Long Screenshot (%) | Multi-Panel (%) | Multi-Window (%) | Partial UI (%) | Photographed (%) | Overall (%) |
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

Appendix L Table 14 and main Table 5 demonstrate how severely real-world observation shifts degrade standard GUI grounders:
- **Established 7B grounders drop sharply under natural shifts:** Across the eight external/baseline 7B models, overall accuracy spans only **43.9%–61.7%**, led by `UI-Venus-Ground-7B` (**61.7%**) and `UI-Ins-7B` (**61.6%**), ahead of `GUI-Actor-7B` (**58.2%**), `JEDI-7B` (**57.4%**), `UI-TARS-1.5-7B` (**54.5%**), base `Qwen2.5-VL-7B` (47.8%), and `GUI-Owl-7B` (**43.9%**).
- **Controlled matched-data gains peak on viewport shifts:** Holding backbone (`Qwen2.5-VL-7B`) and training data (`GUI-Actor`) constant, `IntentLoc-GUI-7B` reaches **66.9%** (+11.1 pp over coordinate-SFT `Qwen2.5-VL-7B-Finetuned` at 55.8%, and +8.7 pp over `GUI-Actor-7B` at 58.2%), with the largest jumps on Multi-window (+21.1 pp to 71.1%) and Partial UI (+22.4 pp to 76.1%). Adding 0.25M grounding samples pushes `IntentLoc-GUI-7B` to **69.3%** (82.5% on Photographed screens).
- **Consistent 3B scaling and hardest shift buckets:** Table 5 confirms the same pattern at 3B (`IntentLoc-GUI-3B` 56.1% vs. `GUI-Actor-3B` 43.7% and SFT 39.2%), while extreme-aspect `Long screenshots` (39.6%–67.2%) and dense `Multi-panel designs` (43.1%–67.8%) remain the toughest categories across all models.

[arXiv:2612.32063v1](https://arxiv.org/html/2612.32063v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

Atypical-GUI-Bench fills an important diagnostic gap with 1,000 manually curated in-the-wild visual shifts, yet single-step static scope, class imbalance, and method co-release bound interpretation.

- **Limitations & confounders:** Because the benchmark is co-released with the `IntentLoc` paper, independent third-party evaluations are needed to rule out any subtle benchmark–method alignment bias despite open data release and matched-data ablations. Category sizes are skewed (40 Photographed and 67 Partial UI vs. 320 Multi-panel), so micro-average weights larger buckets heavily; external 7B models differ in training data budgets; and current evaluations cover only 3B/7B open models, omitting 27B–72B specialist grounders and closed frontier VLMs.
- **Remaining gap & next control:** Multi-step interactive recovery under dynamic overlays and negative/absent-target refusal (when a partial crop omits the requested control) remain unmeasured. Next controls should expand the Photographed and Partial-UI buckets, report macro-average alongside micro-average, benchmark 27B+ and closed frontier VLMs, and introduce negative ungroundable crops.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.32063v1](https://arxiv.org/html/2612.32063v1) · [Project page](https://intentloc.vercel.app/) · [Official GitHub](https://github.com/fansunqi/IntentLoc) · [HuggingFace Dataset](https://huggingface.co/datasets/fansunqi/Atypical-GUI-Bench)
