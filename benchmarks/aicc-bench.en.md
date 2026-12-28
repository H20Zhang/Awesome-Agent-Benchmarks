# AICC Bench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-18` · [Original source](https://arxiv.org/html/2612.30293v1)<br>
> **Realtime1-Mini (Full-duplex) — Web 5 s Spoken Accuracy (%): 35.9%** (best of 5 systems (Web Full 60.1%, Calls 43.2%; Docs 5 s 14.0%, Full 68.4%)); **AmphionLive-4B (Full-duplex) — Web 5 s Spoken Accuracy (%): 18.4%** (5 s runner-up despite 2.2% Source F1, overtaking fastest-onset 68.1% Source F1 MoshiRAG (6.5%))<br>
> <sub>Table 3: AICC Bench 732 held-out Fixed-schedule Web calls (1,360 questions, 979,110-passage BM25 index, 2x H100 live replay), 5-second timely spoken accuracy (%). <em>Caller audio is clean English synthetic TTS on non-adaptive scripts, and grading depends on Whisper transcription into LLM judges.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](aicc-bench.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-rag) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/aicc-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | RAG / Agentic Retrieval · 🔭 Frontier · `2026-12-18` |
| **Core Focus** | Full-duplex streaming voice RAG benchmark (1,092 stereo English calls, 4.81 caller hours, 1,910 questions over Web 979K and Docs 25K BM25 indices) jointly scoring history-conditioned search triggering, evidence delivery, and time-bounded spoken accuracy (5s, 10s, Cut, Full). |
| **Evaluation Facets** | `Iterative agentic search` · `Live and evolving corpora` · `Multimodal retrieval` · `Reliability and robustness` · `Conversation and long histories` · `Documents and corpora` · `Web and live search` · `Answer quality` · `Retrieval quality` · `Efficiency and cost` · `Deterministic metric` · `LLM judge` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.30293v1) · [📦 Data](https://huggingface.co/datasets/Scicom-intl/Synthetic-Stereo-Calls) · [🌐 Project](https://sunggukcha.github.io/aicc-bench/) · [📊 Results JSON](../data/results/aicc-bench.json) · [📚 Citations: 0](https://openalex.org/W7253787053) |
| **Related Benchmarks** | [MERRIN](merrin.en.md) · [EvidenceAgentBench](evidenceagentbench.en.md) · [StreamDR](streamdr.en.md) · [InSite-Bench](insite-bench.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/aicc-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/aicc-bench-light.svg" />
  <img alt="AICC Bench primary-track score comparison chart (Web 5 s Spoken Accuracy (%))" src="../assets/charts/aicc-bench-light.svg" width="100%" />
</picture>

<sub>Web 5 s Spoken Accuracy (%) · 20 recorded entries · 2 backbone models · Best recorded: 35.9% (Realtime1-Mini (+ Qwen4-35B-A3B FP8 reader) / Realtime1-Mini) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/aicc-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all 7 main sections of the primary paper (covering call collection Table 1, held-out Fixed-schedule BM25 main Table 3, behavioral diagnostics Table 4, post-search information-loss analysis Section 6.1, deadline curve Figure 1, Fixed vs. Wait paired schedules Table 11, and Section 7 conclusions/AI disclosure), and verified the official project page and HuggingFace Synthetic-Stereo-Calls dataset are accessible online. No independent experiment reproduction.

[arXiv:2612.30293v1](https://arxiv.org/html/2612.30293v1) · [Project page](https://sunggukcha.github.io/aicc-bench/) · [HuggingFace Dataset](https://huggingface.co/datasets/Scicom-intl/Synthetic-Stereo-Calls)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

AICC Bench measures **end-to-end streaming search triggering, evidence delivery, and time-bounded spoken accuracy for full-duplex voice assistants**—tracing whether a live voice agent decides when to search based on call history, retrieves the right passage, and actually delivers the correct answer to the caller before conversational deadlines expire.

- **Two complementary stereo-call collections:** The dataset comprises **1,092 scripted English stereo calls** (4.81 caller hours, 5,622 caller turns, 1,910 knowledge questions interleaved with 3,712 non-question turns such as greetings and hesitations, plus 9,240 isolated training calls, Table 1) split across **Web** (892 calls; 732 held-out calls / 1,360 questions built from MS MARCO over a 979,110-passage BM25 index where 674 follow-ups reuse earlier passages to test unnecessary re-search) and **Docs** (200 held-out calls / 250 version-specific software questions across Kubernetes, PostgreSQL, CloudNativePG, CPython, Apache Spark, and Terraform AWS with 124 multi-fact items over a 25,251-passage BM25 index). Caller clips (3–8 turns/call, 24 kHz `Qwen3-TTS`) never presuppose specific assistant replies, enabling exact cross-system replay.
- **Full-chain event logging & deadline-aware grading:** Calls stream in 20 ms frames while logging both audio channels, search invocations, retrieval arrival times, and word timestamps. Evaluation tracks (1) history-conditioned search triggering (`Source F1`, `Reference F1`, and non-question false-positive rate `FP`), (2) whether supporting evidence arrives before speech ends (`Hit`), and (3) spoken correctness across deadlines: **5 s**, **10 s**, next caller onset (**Cut**), reply end (**Full**), follow-ups (**Later**), and whole-call pass rate (**Calls**).
- **Compared to prior benchmarks:** Unlike offline multi-turn text RAG ([MTRAG-UN](mtrag-un.en.md)), static multimodal search ([MERRIN](merrin.en.md)), or streaming video deep research ([StreamDR](streamdr.en.md), [LiveDRBench](livedrbench.en.md)), AICC Bench introduces replayable full-duplex barge-in voice calls with asynchronous tool execution and demonstrates that shifting only the time deadline can reverse rankings on the exact same recordings.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

AICC Bench compares native full-duplex voice RAG assistants and streaming ASR–LLM–TTS cascades on matched 2×H100 hardware, identical BM25 indices, and identical caller schedules while isolating each source of latency and loss.

- **Five systems & shared reader/index controls:** Five systems run all 932 held-out calls (732 Web + 200 Docs; 4,660 replays and 8,050 scheduled questions) under the `Fixed` schedule on 2×H100 GPUs querying identical BM25 indices (up to 5 hits, Table 3). All three full-duplex systems (`MoshiRAG`, `AmphionLive-4B`, `Realtime1-Mini`) share `Qwen4-35B-A3B` (FP8) as retrieval reader, while the two streaming cascades (`Qwen3.8-27B` and `Qwen4-35B-A3B`) share `MiMo-V2.5-ASR` and `Qwen3-TTS` (8-frame playout start; caller speech cancels pending output).
- **Transcription, dual grading & schedule ablations:** Spoken responses are transcribed via `Whisper large-v3-turbo` and graded against mandatory facts and passage quotations by `DeepSeek-V4.1-Flash`, cross-checked by `Qwen4-35B-A3B` (agreeing closely at 113 vs. 43 and 115 vs. 43 on 132 matched Docs items, Section 6.1). Table 11 pairs `Fixed` interruption schedules against `Wait` schedules and six retrieval-off voice models (`Moshika`, `Moshiko`, `GLM-4-Voice-of-Reason-9B`, `MiniCPM-o-4.5`, `Step-Audio-2-mini`), isolating how buffering and retrieval latency collapse under live conversational turn-taking.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Table 3 (Held-out Web split): All 732 held-out Fixed-schedule English stereo voice calls (1,360 knowledge questions over a shared 979,110-passage BM25 index, streamed at 20 ms frames on 2x H100 GPUs, transcribed by Whisper large-v3-turbo, graded by DeepSeek-V4.1-Flash and cross-checked by Qwen4-35B-A3B), reporting Search Source F1 (%), evidence Hit (%), median Start latency (s), and spoken accuracy at 5 s, 10 s, Cut, Full, and whole-Call (%).

| System | Source F1 (%) | Hit (%) | Start (s) | 5 s (%) | 10 s (%) | Cut (%) | Full (%) | Calls (%) |
|---|---|---|---|---|---|---|---|---|
| Realtime1-Mini | 45.1 | 31.1 | 1.18 | 35.9 | 58.0 | 58.9 | 60.1 | 43.2 |
| AmphionLive-4B | 2.2 | 1.9 | 1.56 | 18.4 | 25.7 | 25.9 | 27.0 | 15.4 |
| Qwen3.8-27B (cascade) | 57.7 | 43.0 | 2.11 | 14.3 | 37.2 | 38.7 | 39.9 | 26.1 |
| Qwen4-35B-A3B (cascade) | 57.2 | 36.0 | 1.72 | 7.0 | 20.2 | 20.6 | 21.5 | 12.0 |
| MoshiRAG | 68.1 | 41.1 | 0.64 | 6.5 | 22.4 | 21.9 | 25.5 | 14.2 |

Table 3 and Figure 1 expose a stark real-time frontier and deadline-driven rank reversals. First, **timely 5-second spoken accuracy stays below 36% everywhere**: on held-out Web calls, leader `Realtime1-Mini` reaches 60.1% at reply end (`Full`) and 43.2% whole-call pass (`Calls`) but only **35.9%** by 5 seconds; on held-out Docs calls (200 calls / 250 questions), `Realtime1-Mini` reaches 68.4% `Full` (63.0% `Calls`) yet drops to **14.0%** at 5 seconds, while all four other systems sit at **0.4%–5.6%** at 5 seconds (4.4%–20.4% `Full`). Second, **fast speech onset and high Search F1 do not guarantee timely spoken answers**: `MoshiRAG` speaks earliest (0.64 s Web, 0.46 s Docs) and posts the highest Web Source F1 (68.1%), yet delivers only 6.5% correct answers within 5 seconds—trailing barely-searching `AmphionLive-4B` (18.4%) by 11.9 points. Section 6.1 traces this to **post-search verbalization loss**: on 132 matched Docs questions where both `Realtime1-Mini` and `MoshiRAG` received required sources and correct reader references, `Realtime1-Mini` succeeded on 113 vs. 43 for `MoshiRAG` (a 53.0-point gap already present in generated text before synthesis). Third, Table 11 shows buffered cascades degrade catastrophically under live interruption (`Qwen3.8-27B` BM25 drops from 68.2% Web / 54.0% Docs under `Wait` to 14.7% / 2.0% under `Fixed`).

[arXiv:2612.30293v1](https://arxiv.org/html/2612.30293v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

AICC Bench brings 20 ms frame-level full-duplex voice interaction and deadline curves into RAG evaluation, yet synthetic speech, scripted non-adaptive callers, and ASR-coupled grading define clear validity bounds.

- **Limitations & confounders:** Caller audio is clean English synthetic `Qwen3-TTS` speech following fixed scripts that do not adapt to assistant responses, so results do not establish performance on non-English calls, noisy telephony acoustics, or interactive human callers. LLMs (`DeepSeek-V4.1-Flash`, `GPT-6 Luna`, `GPT-6.1 Terra`) assisted with script writing, answer keys, and verification; spoken grading depends on `Whisper large-v3-turbo` transcripts feeding LLM graders, so ASR transcription errors propagate into accuracy. Furthermore, the authors prove a harder retrieval index can inflate Search F1 (+13.0 pp on `MoshiRAG`) without changing a single model decision, making F1 unsafe to read without evidence coverage.
- **Remaining gap & next control:** Primary held-out evaluations test five local open-weight systems over BM25 (dense retrieval is tested only for cascades in Table 11), omitting proprietary realtime voice APIs, adaptive user simulators/humans, telephony noise, and prosody/barge-in naturalness audits. Next controls should add adaptive callers, noisy 8 kHz telephony tracks, dense/hybrid retrievers for full-duplex models, and matched latency-accuracy sweeps against commercial realtime voice agents.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.30293v1](https://arxiv.org/html/2612.30293v1) · [Project page](https://sunggukcha.github.io/aicc-bench/) · [HuggingFace Dataset](https://huggingface.co/datasets/Scicom-intl/Synthetic-Stereo-Calls)
