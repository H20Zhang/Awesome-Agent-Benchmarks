# EgoDays

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-19` · [Original source](https://arxiv.org/html/2612.32646v1)<br>
> **AKS (Offline) · Qwen2.5-VL-7B — Overall MCQ Accuracy (%): 43.4%** (best of 10 methods (Deviation 31.7% vs. 77.7% GT evidence; 49.7% on Qwen2.5-VL-32B)); **Reservoir (Online) · Qwen2.5-VL-7B — Overall MCQ Accuracy (%): 36.4%** (best of 7 online streaming methods (StreamForest-7B 32.8% with Routine 46.9% / Deviation 20.4%))<br>
> <sub>Table 3: Full EgoDays 1,000 4-rotation MCQs (fixed Qwen2.5-VL-7B answerer over 28-day 1 fps streams), overall accuracy (%). <em>Histories compose clips across sources without persistent wearer/object identity or speech, and v1 has no public code/data URL yet.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](egodays.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-memory) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/egodays.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Agent Memory · 🔭 Frontier · `2026-12-19` |
| **Core Focus** | 28-day composed egocentric video memory benchmark built with EgoSandbox (5 profiles, 498.8 hours, 1,000 4-way rotated MCQs) testing routine recognition and deviation detection across recurring daily life; best method reaches 43.4% vs. 77.7% GT evidence. |
| **Evaluation Facets** | `Long-term recall` · `State update` · `Multimodal memory` · `User state and personalization` · `Multi-source and heterogeneous data` · `Offline execution traces` · `Answer quality` · `Retrieval quality` · `Deterministic metric` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.32646v1) · [📊 Results JSON](../data/results/egodays.json) · [📚 Citations: 0](https://openalex.org/W7254011348) |
| **Related Benchmarks** | [LifeTrail](lifetrail.en.md) · [R²-MobileMemory](r2-mobilememory.en.md) · [HEAMS](heams.en.md) · [LongMemEval-V2](longmemeval-v2.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/egodays-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/egodays-light.svg" />
  <img alt="EgoDays primary-track score comparison chart (Overall MCQ Accuracy (%))" src="../assets/charts/egodays-light.svg" width="100%" />
</picture>

<sub>Overall MCQ Accuracy (%) · 30 recorded entries · 4 backbone models · Best recorded: 43.4% (AKS (Offline) / Qwen2.5-VL-7B) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/egodays.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all main sections (Introduction, Related Work, Towards Everyday Egocentric Assistants, Experiments, Why Do Memory Methods Fail?, Discussion, Conclusion) and Appendices A–E of the primary paper covering egocentric-benchmark Table 1, question-template Table 2, 10-method main Table 3, 4-VLM backbone Table 4, ATUS schedule Tables 5–6, and Limitations Appendix A. No independent experiment reproduction; v1 does not yet list a public code or dataset URL.

[arXiv:2612.32646v1](https://arxiv.org/html/2612.32646v1)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

EgoDays (built with the configurable **EgoSandbox** generator) measures **long-horizon egocentric video memory across weeks of repetitive daily life**, specifically testing whether memory systems can simultaneously **recognize recurring daily routines** and **detect specific deviations** as highly similar days accumulate.

- **EgoSandbox schedule composition & 498.8-hour 28-day streams:** Grounded in American Time Use Survey (ATUS) occupational schedules, EgoSandbox parameterizes `routine strength` and `deviation rate` to generate multi-day agendas, then composes 1 fps timestamped videos from Ego4D, Ego-Exo4D, NextMe-800, RekaDaily, and YouTube first-person recordings under VLM-checked spatial and temporal consistency constraints. **EgoDays** tracks 5 occupational profiles (barista, truck driver, fast-food cook, office worker, carpenter; deviation rates 0.05–0.55) over 28 days each, totaling **498.8 hours** (99.8 h average per profile). Structured episode textualization (`GPT-6.1-Terra` + `Qwen3-VL-32B-Instruct`, 97.0% human-verified) and rule templates yield **1,000 four-way MCQs** across **Within-day (34.3%)**, **Cross-day (32.8%)**, **Routine (14.3%)**, and **Deviation (18.6%)** (36% requiring evidence >1 week old), filtered against blind `DeepSeek-V4-Flash` guessing and fully human-checked (97.8% answers verified, flagged items revised).
- **Compared to prior benchmarks:** Unlike shorter recorded egocentric benchmarks without explicit routine-versus-deviation controls (EgoSchema, HourVideo, EgoLifeQA, [RoboLiveMem](robolivemem.en.md)) or dialogue-based multimodal memory suites ([Beyond Recall](beyond-recall.en.md), [MemEye](memeye.en.md)), EgoDays extends continuous personal streams to 28 days (~100 h per user) while systematically testing interference between recurring routines and rare exceptions.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

EgoDays evaluates ten offline and online video-memory methods under one unified causal streaming protocol, supplemented by multi-VLM backbone scaling and retention-versus-utilization error attribution.

- **Causal streaming setup & ten evaluated systems:** Each method consumes a 28-day history at 1 fps and answers questions at designated timestamps using only prior footage. All non-trained methods answer via fixed `Qwen2.5-VL-7B` with up to 64 frames (512×512, ~21K tokens), comparing 3 offline selectors (`Uniform`, `AKS`, `VideoTree`) against 7 online memories (unbounded caption index `EgoRAG`, fixed frame buffers `SimpleStream` 4 fr. / `FIFO` 64 fr. / `Reservoir` 64 fr., 2 GiB compressed visual tokens `FluxMem`, plus trained streaming architectures `StreamForest-7B` with 64 MiB event tree and `StreamTTT-4B` with 2 GiB KV+fast weights). Every question is evaluated across all 4 rotated option permutations (chance 25%).
- **Oracle bounds & backbone scaling:** Table 3 anchors performance between `No video` (20.7%) and annotated `GT evidence` frames (77.7%). Table 4 scales answering backbones to `LLaVA-OV-7B`, `InternVL3.5-8B`, and `Qwen2.5-VL-32B`: rankings stay invariant (`AKS` leads at 49.7% on 32B vs. 82.0% GT evidence, `FIFO` trails at 26.4%), showing that memory-day localization rather than backbone size is the primary bottleneck.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Table 3: Full EgoDays benchmark (5 occupational profiles × 28 days totaling 498.8 h of 1 fps composed egocentric video, 1,000 four-option MCQs); all non-trained methods answer with fixed Qwen2.5-VL-7B (up to 64 frames at 512×512), averaged across 4 option rotations (%, chance 25%), with GT evidence and No video references.

| Method | Within Event (%) | Within Temporal (%) | Cross Single (%) | Cross Multi (%) | Routine (%) | Deviation (%) | Overall (%) |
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

EgoDays sits deep in the unsaturated frontier regime: even offline `AKS`, which sees the question before scanning all 28 days, reaches only **43.4%** overall versus **77.7%** with `GT evidence`. Among online memories, simple uniform `Reservoir` sampling (**36.4%**) outperforms every specialized streaming system (`StreamForest-7B` 32.8%, `FluxMem` 32.6%, `StreamTTT-4B` 28.0%, `EgoRAG` 24.8%). Crucially, **summarized memories preserve routines while erasing exceptions**: `StreamForest-7B` merges similar event nodes to lead Routine accuracy (**46.9%**), yet collapses to the lowest Deviation score (**20.4%**, matching `No video` at 20.2%), and no method exceeds 31.7% on Deviations (vs. 65.2% GT evidence). Section 5 diagnostics show that failure is not merely dropped frames (`AKS` retains evidence frames on 77% of questions, `VideoTree` on 56%): even when the relevant frame is in memory, answering accuracy stays at 42%–50% because visually similar days bury the target day.

[arXiv:2612.32646v1](https://arxiv.org/html/2612.32646v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

EgoDays pioneers controllable 28-day egocentric routine-and-deviation memory testing, yet composed clips, silent MCQ templates, and pending public code/dataset release bound its current scope.

- **Limitations & confounders:** Except for the office worker (primarily one NextMe-800 wearer), 28-day streams stitch clips from multiple recordings, so hands, companions, and meal/leisure locations shift across clips; EgoDays therefore cannot test persistent cross-day object/person tracking (e.g., where keys were left). Daily footage spans 2.2–6.6 hours with unrecorded gaps skipped, follows US full-time worker ATUS schedules with five deviation types, and fixes one `(routine strength, deviation rate)` pair per profile (confounding profile and rate). Questions are template MCQs over four LLM-extracted visual fields (activity, main object, food, place) with no speech/audio track; additionally, v1 does not yet publish a public GitHub or dataset URL.
- **Remaining gap & next control:** Open-ended recall, audio-visual everyday dialogue memory, persistent cross-day object state, and streaming latency/compute overhead remain unmeasured. Next controls should verify public release of EgoSandbox/EgoDays artifacts, run controlled single-profile sweeps over routine strength and deviation rate, and introduce anomaly-aware temporal indexing baselines.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.32646v1](https://arxiv.org/html/2612.32646v1)
