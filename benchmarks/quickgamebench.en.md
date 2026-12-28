# QuickGameBench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-23` · [Original source](https://arxiv.org/html/2612.40075v1)<br>
> **GPT-6.1 Terra · openai-skydive — Mean Score (0–1): 0.605** (best of 18 AI systems (31/60 clears, 95% CI [0.56, 0.64]; same weights in Codex SDK 0.018)); **Qwen4-35B-A3B (FP8) · local-inference — Mean Score (0–1): 0.126** (best non-live-video harness (4/60 clears, 0.21 s latency, $0.66/pass)); **GPT-6.3 Astra · codex-agent-sdk — Mean Score (0–1): 0.105** (best turn-based remote API (3/60 clears, 2.82 s latency; Claude Opus 5.5 0.064))<br>
> <sub>Table 2 & Appendix Table B1: Full QuickGameBench 20 non-pausing HTML5 games (3 trials/game = 60 episodes/system), Mean Normalized Score (0-1); 5-person human panel averages 0.793 (72/100 clears). <em>Live-video streaming (openai-skydive) beats turn-based loops by 34x on identical weights, making this a full perception-action loop comparison; Skydive latency and USD cost are unreported.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](quickgamebench.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-gui) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/quickgamebench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Computer-Use & GUI Agents · 🔭 Frontier · `2026-12-23` |
| **Core Focus** | Non-pausing realtime visual computer-control benchmark of 20 original 30-60s deterministic HTML5 games (24 fps 768x768 RGB input, async keyboard/mouse output, no score display), exposing a 34x harness gap for GPT-6.1 Terra between live-video Skydive (0.605) and turn-based Codex SDK (0.018) against a 0.793 human panel. |
| **Evaluation Facets** | `Web action execution` · `Visual grounding and element localization` · `Dynamic UI and safety robustness` · `Long-horizon UI planning` · `Web and live search` · `Multimodal and GUI` · `Execution success` · `Efficiency and cost` · `Deterministic metric` · `Executable verification` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.40075v1) · [💻 Code](https://github.com/gstar-2026-team-project/QuickGameBench) · [🌐 Project](https://quickgamebench.com) · [📊 Results JSON](../data/results/quickgamebench.json) · [📚 Citations: 0](https://openalex.org/W7254366442) |
| **Related Benchmarks** | [Online-Mind2Web](online-mind2web.en.md) · [DeepWork](deepwork.en.md) · [DuplexGUI](duplexgui.en.md) · [OSWorld 2.0](osworld-2.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/quickgamebench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/quickgamebench-light.svg" />
  <img alt="QuickGameBench primary-track score comparison chart (Mean Normalized Score (0–1))" src="../assets/charts/quickgamebench-light.svg" width="100%" />
</picture>

<sub>Mean Normalized Score (0–1) · 18 recorded entries · 15 backbone models · Best recorded: 0.605 (openai-skydive (Live-video) / GPT-6.1 Terra) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/quickgamebench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all main sections (Introduction, Benchmark Design, 20 Games & Scoring, Evaluation Setup, Results Table 2 and latency-vs-capability analysis, Discussion & Limitations) and Appendix B (full 21-row leaderboard Table B1 and per-game matrix Table B2) of arXiv:2612.40075v1, and verified quickgamebench.com and the official GitHub repository are accessible online. No independent experiment reproduction.

[arXiv:2612.40075v1](https://arxiv.org/html/2612.40075v1) · [Official Leaderboard](https://quickgamebench.com) · [Official GitHub](https://github.com/gstar-2026-team-project/QuickGameBench)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

QuickGameBench defines **non-pausing realtime visual computer control and low-latency perception-action loops** as its measurement object, challenging the turn-based pause assumption of standard computer-use benchmarks by forcing agents to perceive 24 fps dynamic scenes and issue asynchronous keyboard/mouse actions while the clock never stops.

- **20 original deterministic 30–60 s HTML5 browser games:** Every game is built from scratch to eliminate memorization and spans tracking, interception, aiming, spatial puzzles, and continuous motor control. Episodes last **30–60 seconds** with **no pausing** and **no on-screen score HUD**; systems receive raw **768×768 RGB frames** at 24 fps and emit async keyboard/mouse actions inside Harbor containers or browser Exam Mode. Deterministic game engines assign steep partial credit in `[0, 1]` (1.0 only upon full clear), bounded by scripted per-game oracles (1.000) and an idle baseline (0.000).
- **Compared to prior benchmarks:** Unlike turn-based desktop suites ([OSWorld 2.0](osworld-2.en.md), [AgenticVBench Pro](agenticvbench-pro.en.md), [ScreenSpot-Pro](screenspot-pro.en.md)) that freeze while a model reasons, or dialogue-focused [DuplexGUI](duplexgui.en.md), QuickGameBench elevates wall-clock latency and continuous visual-motor coordination to first-class bottlenecks, calibrated against a 5-person human panel (0.793 mean, 72/100 clears).
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

QuickGameBench benchmarks **18 AI systems across 6 solver families** under identical 3-trial Harbor/browser rules while logging request latency and dollar cost to ensure fair comparison across architectures.

- **Six solver families & 60-episode statistical protocol:** Tested harnesses cover live-video `openai-skydive`, local-GPU `local-inference` (`Qwen4-35B-A3B FP8`, `Inkling 2 Mini`, `Nemotron 3 Nano Omni`, `Qwen3.5-9B/0.8B`), `codex-agent-sdk` (`GPT-6.3 Astra`, `GPT-6.2 Sol`, `GPT-6.1 Terra`, `GPT-6 Luna`), `claude-agent-sdk` (`Claude Opus 5.5`, `Fable 5.2`, `Sonnet 5.5`, `Haiku 5.5`), low-overhead `decisions` (`mammoth-1`, `GPT-6 Luna`, `Jev 1.14.0`), and `openai-realtime` (`GPT-realtime-2.1-mini`). Every AI system plays **3 trials/game (60 episodes)**, reporting mean score with 95% CI, clears, mean request latency, and 20-game pass cost.
- **Matched-weight harness controls:** Running identical weights in contrasting harnesses (`GPT-6.1 Terra` in `openai-skydive` vs. `codex-agent-sdk`; `GPT-6 Luna` in `openai-decisions` vs. `codex-agent-sdk`) directly isolates loop architecture from backbone capability.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Table B1: Full QuickGameBench 20 non-pausing HTML5 games (3 trials/game = 60 episodes per AI system, raw 768x768 RGB frames at 24 fps, no score HUD, steep partial credit in [0, 1]; 5-person human panel over 100 episodes), reporting Mean Score (0-1), Cleared episodes, mean request Latency (s), and estimated 20-game pass Cost (USD).

| Model / System | Mean Score (0-1) | Cleared | Latency (s) | Cost (USD) |
|---|---|---|---|---|
| Human panel (n=5) | 0.793 | 72/100 | – | – |
| GPT-6.1 Terra (openai-skydive) | 0.605 | 31/60 | – | – |
| Qwen4-35B-A3B (FP8, local-inference) | 0.126 | 4/60 | 0.21 | 0.66 |
| GPT-6.3 Astra (codex-agent-sdk) | 0.105 | 3/60 | 2.82 | 1.96 |
| Inkling 2 Mini (local-inference) | 0.089 | 3/60 | 0.21 | 1.12 |
| Claude Opus 5.5 (claude-agent-sdk) | 0.064 | 1/60 | 2.31 | 2.17 |
| mammoth-1 (local-decisions) | 0.038 | 1/60 | 0.31 | 0.37 |
| Claude Fable 5.2 (claude-agent-sdk) | 0.033 | 0/60 | 3.19 | 4.65 |
| GPT-6.2 Sol (codex-agent-sdk) | 0.033 | 0/60 | 2.39 | 0.68 |
| GPT-6 Luna (openai-decisions) | 0.021 | 0/60 | 0.54 | 0.20 |
| GPT-6.1 Terra (codex-agent-sdk) | 0.018 | 0/60 | 2.71 | 0.31 |
| GPT-realtime-2.1-mini (openai-realtime) | 0.015 | 0/60 | 1.55 | 0.46 |

Table 2 and Appendix Table B1 reveal a striking loop-architecture and latency hierarchy:
- **Live-video Skydive leads all AI yet trails humans:** `openai-skydive` (`GPT-6.1 Terra`) scores **0.605** (95% CI [0.56, 0.64], 31/60 clears, sweeping 9 games 3/3), far above every other AI system but still 0.188 below the 5-person human panel (**0.793**, [0.74, 0.85], 72/100 clears) and near zero on continuous-motor titles (`Paddle Bounce` 0.02, `Orchard Slash` 0.03).
- **A 34× harness gap on identical weights:** Moving `GPT-6.1 Terra` from live-video `openai-skydive` (**0.605**) into turn-based `codex-agent-sdk` (2.71 s latency) collapses performance **34× to 0.018** (0/60 clears). All 17 non-live-video API and local harnesses fall between **0.002 and 0.126**, with 12 clearing **0/60** trials.
- **Fast local VLMs beat slower remote frontier APIs:** Local `Qwen4-35B-A3B (FP8)` at **0.21 s** latency leads all 17 non-Skydive systems at **0.126** (4/60 clears, $0.66), ahead of remote `GPT-6.3 Astra` (**0.105**, 2.82 s, 3/60) and `Claude Opus 5.5` (**0.064**, 2.31 s, 1/60), while 0.21 s `Inkling 2 Mini` (**0.089**) outscores every turn-based Claude 5.5/5.2 configuration.

[arXiv:2612.40075v1](https://arxiv.org/html/2612.40075v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

QuickGameBench sharply exposes the realtime control blind spot of turn-based computer-use agents through 20 contamination-free browser games, yet arcade abstraction, latency confounding, and missing Skydive telemetry bound interpretation.

- **Limitations & confounders:** Leaderboard spread is heavily dominated by perception-action loop architecture and wall-clock latency rather than model weights alone (remote APIs incur network round-trip penalties relative to 0.21 s local GPUs); top-scoring proprietary `openai-skydive` omits latency, control-frequency, and USD cost telemetry; and 30–60 s synthetic 2D arcade games exclude document semantics, multi-window software workflows, and long-horizon memory.
- **Remaining gap & next control:** Realtime productivity UIs (timeline scrubbing, vector canvas dragging, live monitoring dashboards), audio cues, and multi-episode adaptation remain unmeasured. Next controls should require standardized latency/cost reporting for live-video harnesses and extend non-pausing evaluation to realistic realtime desktop/web productivity tasks.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.40075v1](https://arxiv.org/html/2612.40075v1) · [Official Leaderboard](https://quickgamebench.com) · [Official GitHub](https://github.com/gstar-2026-team-project/QuickGameBench)
