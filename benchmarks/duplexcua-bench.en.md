# DuplexCUA-Bench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-19` · [Original source](https://arxiv.org/html/2612.32416v2)<br>
> **Gemini 4 Live — EN Web Pass Rate (%): 51.8%** (EN Web best (33.5% unassisted; drops to 11.3% on macOS)); **GPT-Live 1.1 (Astra) — EN macOS Pass Rate (%): 47.8%** (EN macOS best (46.6% Web, 71.7% side-talk, but only 13.3% stop)); **Cascade (Qwen3.8-27B) — EN Web Unassisted (%): 44.4%** (highest unassisted rate & tied #1 ZH Web (42.8%); 44.9% EN Web overall)<br>
> <sub>Tables 3–4: DuplexCUA-Bench EN Web human recordings (421 items, 15 self-hosted apps, AX-tree GUI) and EN macOS human recordings (274 items), Overall Pass Rate (%). <em>Main evaluation uses element-level AX-tree GUI actions rather than raw pixels; spoken checks use GPT-6.1-Terra; Section 5 Skydive covers a non-comparable 589/695 subset.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](duplexcua-bench.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-gui) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/duplexcua-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Computer-Use & GUI Agents · 🔭 Frontier · `2026-12-19` |
| **Core Focus** | Bilingual full-duplex spoken computer-use benchmark spanning 15 self-hosted Web apps (421 EN + 421 ZH items) and 14 native macOS apps (274 EN items) with human-recorded speech and state-triggered interruptions, revealing all 9 evaluated voice agents score at or below 51.8% on Web and 47.8% on macOS. |
| **Evaluation Facets** | `Desktop OS control` · `Web action execution` · `Environment state verification` · `Dynamic UI and safety robustness` · `Long-horizon UI planning` · `Conversation and long histories` · `Web and live search` · `Multimodal and GUI` · `Multi-source and heterogeneous data` · `Execution success` · `Trajectory quality` · `Robustness and safety` · `Efficiency and cost` · `Deterministic metric` · `Executable verification` · `LLM judge` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.32416v2) · [💻 Code](https://github.com/cybopal/full-duplex-cua-bench) · [📦 Data](https://huggingface.co/datasets/cybopal/full-duplex-cua-bench) · [🌐 Project](https://lab.cybopal.com/full-duplex-cua-bench) · [📊 Results JSON](../data/results/duplexcua-bench.json) · [📚 Citations: 1](https://openalex.org/W7253977793) |
| **Related Benchmarks** | [DuplexGUI](duplexgui.en.md) · [OSWorld 2.0](osworld-2.en.md) · [DeepWork](deepwork.en.md) · [MyPCBench](mypcbench.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/duplexcua-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/duplexcua-bench-light.svg" />
  <img alt="DuplexCUA-Bench primary-track score comparison chart (Overall Pass Rate (%))" src="../assets/charts/duplexcua-bench-light.svg" width="100%" />
</picture>

<sub>Overall Pass Rate (%) · 23 recorded entries · 9 backbone models · Best recorded: 51.8% (Full-Duplex Live Voice / Gemini 4 Live) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/duplexcua-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all main sections (Introduction, Benchmark Design, Evaluation Protocol, Main Results Tables 3–4 and five-dimension analysis, Section 5 Skydive native-interface study, Discussion & Limitations) of arXiv:2612.32416v2, and verified the project page, GitHub repository, and HuggingFace dataset are accessible online. No independent experiment reproduction.

[arXiv:2612.32416v2](https://arxiv.org/html/2612.32416v2) · [Project page](https://lab.cybopal.com/full-duplex-cua-bench) · [Official GitHub](https://github.com/cybopal/full-duplex-cua-bench) · [HuggingFace Dataset](https://huggingface.co/datasets/cybopal/full-duplex-cua-bench)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

DuplexCUA-Bench defines **full-duplex spoken computer-use under live human audio streams** as its measurement object, testing whether voice-driven computer agents can operate web and desktop GUIs concurrently while handling speech disfluencies, mid-execution goal revisions, progress questions, background side-talk, and urgent stop commands.

- **1,116 bilingual Web + macOS items with state-triggered playback:** Built atop **15 self-hosted Web apps** (111 base tasks expanded into **421 English + 421 Chinese** items) and **14 native macOS apps** (91 base tasks expanded into **274 English** items), the suite pairs **human recordings from 16 English and 6 Mandarin speakers** with matched `Qwen3-TTS` audio. Six interruption groups spanning 14 item types cover baseline execution, disfluent openings (pauses/self-corrections), goal changes (modify/append/undo/switch/insert), same-goal queries/backchannels, background/side-talk distractors, and stop commands. Crucially, interruption clips fire on live application state triggers rather than fixed wall-clock timers.
- **Compared to prior benchmarks:** Unlike TTS-only [DuplexGUI](duplexgui.en.md) or text-prompted [OSWorld-Verified](osworld-verified.en.md) and [MacArena](macarena.en.md), DuplexCUA-Bench releases open human-recorded bilingual audio, native macOS coverage, and five orthogonal diagnostic axes that separate raw pass rates from unassisted autonomy, action adjustment, responsiveness latency, and side-talk selectivity.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

DuplexCUA-Bench evaluates **9 voice-enabled computer-use systems**—spanning commercial realtime speech APIs, a classic ASR+LLM+TTS cascade, and an open omni model—under a unified element-level AX-tree GUI harness and five-dimension protocol for fair comparison.

- **Unified AX-tree harness & five evaluation axes:** Main Tables 3–4 benchmark `Gemini 4 Live`, `Qwen3.8-Omni-Flash-Realtime`, `GPT-Live 1.1 (Astra)`, `GPT-Live 1.1 (Luna)`, `GPT-Realtime 2.1`, `Grok Voice 3.0`, `Seeduplex`, `Cascade (Qwen3.8-27B)`, and `Omni route (Qwen3-Omni-30B)`. Programmatic state verifiers grade all GUI outcomes, while `GPT-6.1-Terra` judges spoken responses and human-assistance turns. Five axes decompose Task Success (Overall and Unassisted), Action Adjustment (135 revision/stop items), Responsiveness (rate and median latency), Interaction Selectivity (side-talk retention on baseline-passed items), and Autonomy.
- **Non-comparable Skydive subset:** Section 5 separately probes `Skydive` via its native visual-audio interface on a retained 589/695 English subset (78.4% total: 74.1% Web, 85.0% macOS); because both task denominator and action interface differ, it is excluded from the primary 9-system leaderboard.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Tables 3 & 4: Full DuplexCUA-Bench human-recording evaluation (421 EN Web items across 15 self-hosted apps; 274 EN macOS items across 14 native apps; element-level AX-tree GUI actions and state-triggered audio playback), reporting EN Web Overall, Unassisted, Action Adjustment, Side-Talk, Stop, and EN macOS Overall pass rates (%).

| Model / System | EN Web Overall (%) | EN Web Unassisted (%) | Action Adjustment (%) | Side-Talk (%) | Stop (%) | EN macOS Overall (%) |
|---|---|---|---|---|---|---|
| Gemini 4 Live | 51.8 | 33.5 | 58.9 | 48.3 | 86.7 | 11.3 |
| Qwen3.8-Omni-Flash-Realtime | 47.3 | 40.1 | 50.6 | 6.7 | 83.3 | 23.0 |
| GPT-Live 1.1 (Astra) | 46.6 | 32.1 | 16.1 | 71.7 | 13.3 | 47.8 |
| GPT-Realtime 2.1 | 45.6 | 41.6 | 57.2 | 20.0 | 86.7 | 14.6 |
| Cascade (Qwen3.8-27B) | 44.9 | 44.4 | 60.0 | 30.0 | 93.3 | 27.4 |
| Grok Voice 3.0 | 43.5 | 40.9 | 53.3 | 20.0 | 76.7 | 17.2 |
| GPT-Live 1.1 (Luna) | 37.1 | 34.4 | 4.4 | 60.0 | 3.3 | 33.9 |
| Seeduplex | 27.8 | 23.8 | 25.6 | 21.7 | 63.3 | 10.2 |
| Omni route (Qwen3-Omni-30B) | 12.8 | 11.6 | 7.2 | 13.3 | 16.7 | 3.6 |

Tables 3 and 4 uncover stark cross-platform divergences and fundamental full-duplex trade-offs:
- **Sub-52% ceiling and sharp Web-vs-macOS rank reversal:** On the 421 EN Web human-recorded items, `Gemini 4 Live` leads at **51.8%**, ahead of `Qwen3.8-Omni-Flash-Realtime` (47.3%), `GPT-Live 1.1 (Astra)` (46.6%), `GPT-Realtime 2.1` (45.6%), and `Cascade (Qwen3.8-27B)` (44.9%). Yet on the 274 EN macOS native-app items, rankings invert sharply: `GPT-Live 1.1 (Astra)` leads at **47.8%**, whereas Web leader `Gemini 4 Live` collapses to **11.3%**.
- **Severe responsiveness-versus-selectivity trade-off:** `GPT-Realtime 2.1` and `Qwen3.8-Omni-Flash-Realtime` achieve high Stop rates (**86.7%**, **83.3%**) and strong Action Adjustment (57.2%, 50.6%), but crumble under side-talk (**20.0%**, **6.7%**; selectivity 1/20 and 0/19). Conversely, `GPT-Live 1.1 (Astra)` resists side-talk best (**71.7%**, 18/22 selectivity) yet misses nearly all Stop commands (**13.3%**, 4/30) and scores only **16.1%** on Action Adjustment.
- **Cascaded ASR+LLM+TTS remains highly competitive on autonomy and Mandarin:** `Cascade (Qwen3.8-27B)` achieves the highest EN Web unassisted pass rate (**44.4%**, 187/189 autonomy), highest Action Adjustment (**60.0%**), highest Stop rate (**93.3%**), and ties `GPT-Realtime 2.1` for first on 421 ZH Web items (**42.8%**), proving that realtime native-voice models cut median response latency (3.9–6.3 s vs. 13.43 s) without yet surpassing cascaded reliability.

[arXiv:2612.32416v2](https://arxiv.org/html/2612.32416v2)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

DuplexCUA-Bench establishes an open, human-recorded bilingual standard for full-duplex spoken computer use across Web and macOS, yet AX-tree abstraction, asymmetric language coverage, and judge reliance bound conclusions.

- **Limitations & confounders:** The primary harness uses element-level AX-tree GUI actions rather than raw-pixel coordinate grounding, which can mask visual perception failures in poorly accessible apps; spoken answers and assistance criteria rely on a single `GPT-6.1-Terra` judge; Mandarin coverage spans only Web (421 items across 5 supported systems) with no Chinese macOS track; and Section 5 `Skydive` runs cover only a non-comparable 589/695 native-interface subset.
- **Remaining gap & next control:** Pure-pixel voice computer-use, overlapping multi-speaker acoustic clutter, speaker-identity authorization, and long-horizon voice sessions remain unmeasured. Next controls should add a raw-pixel action track alongside AX-tree, extend Mandarin tasks to macOS, and evaluate native-interface systems on the full 695-item English split.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.32416v2](https://arxiv.org/html/2612.32416v2) · [Project page](https://lab.cybopal.com/full-duplex-cua-bench) · [Official GitHub](https://github.com/cybopal/full-duplex-cua-bench) · [HuggingFace Dataset](https://huggingface.co/datasets/cybopal/full-duplex-cua-bench)
