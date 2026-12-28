# ALET

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-23` · [Original source](https://arxiv.org/html/2612.39880v1)<br>
> **Gemma-4-26B-A4B-it (On/BF16) — Decision Accuracy (%): 90.94%** (rank 1 of 17 TFCL configs (95% CI [87.3, 94.2], 68.06% Hard, 56/80 perfect)); **MiMo-V2.6-Pro (On/FP8) — Hard Decision Accuracy (%): 72.22%** (rank 1 on 26 Hard dialogues (89.26% Decision; Muse-Glimmer-1.5-30B 70.83% Hard))<br>
> <sub>Table 2: ALET (TFCL) fixed-prefix exact-match Decision accuracy (%) over 298 action positions across 100 multi-turn Turkish dialogues. <em>TFCL rows mix reasoning modes, quantizations, and token caps; top 9 configs have overlapping cluster CIs and the 72-decision Hard slice yields zero Holm-significant pairs.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](alet.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-tool) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/alet.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Tool-Use & Enterprise Workflows · 🔭 Frontier · `2026-12-23` |
| **Core Focus** | Multi-turn Turkish conversational function-calling benchmark and TFCL leaderboard spanning 100 native Turkish dialogues across 11 domains (298 action decisions excluding 192 trivial post-result stops), 28 evaluated configurations (13,720 predictions), and conversation-cluster bootstrap + Holm significance auditing. |
| **Evaluation Facets** | `Function and API calling` · `Multi-turn user collaboration` · `Conversation and long histories` · `Offline execution traces` · `Execution success` · `Trajectory quality` · `Deterministic metric` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.39880v1) · [📦 Data](https://huggingface.co/datasets/canbingol/turkish-conversational-tool-call) · [📊 Results JSON](../data/results/alet.json) · [📚 Citations: 0](https://openalex.org/W7254366670) |
| **Related Benchmarks** | [CRM-Agent-Bench](crm-agent-bench.en.md) · [MultiVerse](multiverse.en.md) · [ToolSandbox](toolsandbox.en.md) · [CCVABench](ccvabench.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/alet-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/alet-light.svg" />
  <img alt="ALET primary-track score comparison chart (Decision Accuracy (%))" src="../assets/charts/alet-light.svg" width="100%" />
</picture>

<sub>Decision Accuracy (%) · 23 recorded entries · 15 backbone models · Best recorded: 90.94% (Reasoning On · BF16 · cap 8192 / Gemma 4 26B A4B) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/alet.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all main sections (Introduction, Benchmark Design and Screening, Evaluation Protocol and Statistical Analysis, TFCL and Expanded Results, Stability and Repeatability, and Limitations) and all five tables (Table 1 action-difficulty breakdown, Table 2 full 28-configuration results, Table 3 detectable-gap analysis, Table 4 ties/repeat comparisons, and Table 5 repeated-run variance), and verified the HuggingFace dataset is accessible online (the paper's GitHub repo and TFCL Space links were unreachable as of 2026-12-28). No independent experiment reproduction.

[arXiv:2612.39880v1](https://arxiv.org/html/2612.39880v1) · [HuggingFace Dataset](https://huggingface.co/datasets/canbingol/turkish-conversational-tool-call)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

ALET (backing the Turkish Function Calling Leaderboard, TFCL) takes **multi-turn conversational tool-calling decisions—when to invoke a tool, when to abstain, and how to populate arguments—in Turkish** as its measurement object, while providing a rigorous statistical audit of ranking resolution on compact multi-turn function-calling leaderboards.

- **Native Turkish dialogues & de-inflated Decision metric:** Fifteen contributors authored 112 native Turkish scenarios across 11 service domains; pilot screening removed 12 easy dialogues solved error-free by `Qwen3.5-0.8B`, leaving **100 active conversations** (20 Easy, 54 Medium, 26 Hard; 288 user turns, **490 assistant positions**, 223 tool-result messages). ALET's core methodological contribution removes **192 trivial post-result stop positions** that inflate naive `Full` scores, defining primary **Decision** accuracy over **298 genuine action decisions** (215 user calls, 73 user no-calls, 10 post-tool chains), plus **Main** (80 medium/hard dialogues, 240 decisions) and **Hard** (26 hard dialogues, 72 decisions).
- **Compared to prior benchmarks:** Unlike English-centric tool suites such as [BFCL](bfcl.en.md), [ComplexFuncBench](complexfuncbench.en.md), [ToolSandbox](toolsandbox.en.md), and [ToolBench](toolbench.en.md), ALET delivers natively authored agglutinative-language multi-turn tool dialogues paired with **conversation-cluster bootstrap 95% CIs**, **Holm-corrected paired swap tests**, and 3-repeat variance audits (4,410 repeated predictions) that quantify exactly which leaderboard gaps are statistically distinguishable.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

ALET evaluates **13,720 predictions across 28 configurations** (17 core TFCL leaderboard configs plus 11 expanded Qwen3/comparison runs) using fixed-prefix offline exact-match replay, explicitly surfacing reasoning-mode, quantization, and token-cap differences affecting fair comparison.

- **Fixed-prefix exact match & four reporting slices:** Every assistant position receives identical gold conversation history and tool outputs, scored by exact function name and argument match across `Decision` (298), `Main` (240), `Full` (490), `Hard` (72), and perfect-dialogue counts `P` (out of 80 Main dialogues).
- **Statistical power & tie analysis:** Pairwise Holm-corrected tests (Tables 3–4) demonstrate that the top 9 TFCL rows (87.58%–90.94% Decision) have heavily overlapping cluster CIs, and on the 72-decision `Hard` subset **zero pairwise differences achieve Holm-corrected significance**, cautioning against over-interpreting small rank swaps on 100-dialogue leaderboards.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Table 2: ALET (Turkish Function Calling Leaderboard, TFCL) 17 core configurations evaluated via fixed-prefix offline exact-match replay across 100 multi-turn Turkish dialogues (11 domains, 490 assistant positions), reporting primary Decision accuracy (298 action positions excluding 192 trivial post-result stops, %) alongside Main (240 medium/hard), Full (all 490), and Hard (26 hard dialogues, 72 decisions) accuracy (%).

| Configuration (Mode/Prec.) | Cap | Decision (%) | Main (%) | Full (%) | Hard (%) |
|---|---|---|---|---|---|
| Gemma-4-26B-A4B-it (On/BF16) | 8192 | 90.94 | 88.75 | 92.86 | 68.06 |
| Nemotron-3.5-Super-VL (On/FP4) | 4096 | 89.93 | 87.50 | 91.63 | 68.06 |
| MiMo-V2.6-Pro (On/FP8) | 4096 | 89.26 | 86.67 | 91.43 | 72.22 |
| Muse-Glimmer-1.5-30B (On/BF16) | 8192 | 87.92 | 85.42 | 91.02 | 70.83 |
| Qwen3.5-27B (Off/BF16) | 1024 | 87.92 | 85.00 | 91.84 | 66.67 |
| GPT-5.6 Terra (Low) | 8000 | 87.92 | 85.00 | 91.43 | 63.89 |
| Gemma-4-31B-it-turbo (Off/FP4) | 4096 | 87.58 | 84.58 | 92.04 | 65.28 |
| Gemma-4-31B-it (Off/BF16) | 1024 | 87.58 | 84.58 | 92.04 | 62.50 |
| Qwen3.8-27B (Off/BF16) | 1024 | 87.58 | 84.58 | 91.02 | 66.67 |
| MAGİBU Melez (On/W4A16) | 8192 | 85.91 | 82.50 | 89.59 | 59.72 |
| Inkling-2-Mini (On/NVFP4) | 8192 | 85.57 | 82.50 | 88.78 | 68.06 |
| Gemma-4-26B-A4B-it (Off/BF16) | 1024 | 84.56 | 80.83 | 90.20 | 55.56 |
| Qwen3.5-9B (Off/BF16) | 1024 | 83.89 | 80.00 | 88.78 | 62.50 |
| DeepSeek-V4.1-Flash-1214 (On/FP8) | 4096 | 82.89 | 80.83 | 84.69 | 68.06 |
| Qwen3.5-2B (Off/BF16) | 1024 | 66.78 | 62.08 | 76.94 | 50.00 |
| Gemma-4-E4B-it (Off/BF16) | 1024 | 66.44 | 61.25 | 78.57 | 50.00 |
| Qwen3.5-0.8B† (Off/BF16) | 1024 | 51.34 | 47.50 | 67.35 | 31.94 |

Table 2 highlights three clear patterns. First, **overall `Decision` accuracy reaches 90.94% while `Hard` dialogues still retain substantial headroom (72.22% peak)**: `Gemma-4-26B-A4B-it (On/BF16)` tops `Decision` at **90.94%** `[87.3, 94.2]` (`Main` 88.75%, 56/80 perfect dialogues), ahead of `Nemotron-3.5-Super-VL` (89.93%) and `MiMo-V2.6-Pro` (89.26%), whereas `MiMo-V2.6-Pro` (**72.22%**) and `Muse-Glimmer-1.5-30B` (**70.83%**) lead the 72-decision `Hard` slice. Second, **enabling reasoning strongly lifts Turkish tool accuracy**: `Gemma-4-26B-A4B-it` gains **+6.38 pp** on `Decision` (90.94% vs. 84.56%) and **+12.50 pp** on `Hard` (68.06% vs. 55.56%) with thinking enabled (8,192 cap vs. 1,024), and in the expanded panel `Qwen3-4B-Thinking-2507` jumps **+13.42 pp** over `Instruct` (83.89% vs. 70.47%). Third, **small non-thinking models (≤4B) lag sharply** (`Qwen3.5-2B` 66.78%, `Gemma-4-E4B` 66.44%, pilot-screened `Qwen3.5-0.8B†` 51.34%).

[arXiv:2612.39880v1](https://arxiv.org/html/2612.39880v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

ALET contributes an open Turkish multi-turn dataset and rare statistical-power rigor, yet offline exact matching, compact 100-dialogue size, and heterogeneous serving setups constrain direct model comparisons.

- **Limitations & confounders:** Single-reference exact matching without human output adjudication can penalize valid alternative tool calls, paraphrases, or equivalent argument formats. Fixed-prefix offline replay cannot measure cascading error recovery in live rollouts. With 100 active conversations (72 Hard decisions), statistical power is limited—top 9 configs have overlapping CIs and Hard shows zero Holm-significant pairs. TFCL rows mix reasoning modes (On/Off/Low), precisions (BF16/FP8/FP4/W4A16/NVFP4), and output caps (1,024–8,192 tokens), confounding model differences. Pilot screening with `Qwen3.5-0.8B` biases its own score downward, and as of 2026-12-28 only the HuggingFace dataset is reachable while the paper's GitHub repo and TFCL Space links fail to resolve.
- **Remaining gap & next control:** The benchmark is Turkish-only and offline, omitting live stateful execution backends, parallel multi-tool dependencies, error recovery, and safety/policy refusals. The next control should restore public harness code, re-evaluate all candidates under matched BF16 precision and reasoning budgets, and expand multi-step Hard dialogues to 300+ conversations for statistically separable frontier rankings.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.39880v1](https://arxiv.org/html/2612.39880v1) · [HuggingFace](https://huggingface.co/datasets/canbingol/turkish-conversational-tool-call)
