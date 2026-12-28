# NextDuplex

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-23` · [Original source](https://arxiv.org/html/2612.39541v1)<br>
> **ZhiVita-Pro — 4-Gate Pass Rate (%): 60.8%** (rank 1 specialized full-duplex agent (73/120, 61.7% State, 1.07 s TTFA)); **Qwen3.8-Flash-RT — 4-Gate Pass Rate (%): 39.2%** (best general end-to-end RT model (GPT-RT-2.1 25.8%, Pipecat+Qwen-Plus 0.8%))<br>
> <sub>Table 4 & Table A6: NextDuplex Tier P3 interactive telephony sandbox (120 episodes, 1.5 s SLA, 100% oracle), deterministic 4-Gate Pass (%) across 7 voice agents. <em>Mandarin narrowband only with single-speaker TTS caller audio, and the leading ZhiVita agents are domain-trained by the benchmark authors.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](nextduplex.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-tool) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/nextduplex.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Tool-Use & Enterprise Workflows · 🔭 Frontier · `2026-12-23` |
| **Core Focus** | Three-tier benchmark for real-world Chinese narrowband (8 kHz PSTN) full-duplex contact-center voice agents spanning 9 standalone perception/duplex/tool modules (P1), 300 controlled narrowband replay probes (P2), and 120 interactive three-view sandbox episodes with 8 tools and deterministic 4-Gate Pass under a 1.5 s SLA (P3). |
| **Evaluation Facets** | `Function and API calling` · `Policy and rule compliance` · `Multi-turn user collaboration` · `Enterprise workflows and CRM` · `Conversation and long histories` · `Databases and tables` · `Execution success` · `Robustness and safety` · `Efficiency and cost` · `Deterministic metric` · `Executable verification` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.39541v1) · [💻 Code](https://github.com/zhivita/NextDuplex) · [📦 Data](https://huggingface.co/datasets/ZhiVita/NextDuplex) · [📊 Results JSON](../data/results/nextduplex.json) · [📚 Citations: 0](https://openalex.org/W7254268181) |
| **Related Benchmarks** | [CRM-Agent-Bench](crm-agent-bench.en.md) · [τ-bench](tau-bench.en.md) · [τ-Knowledge](tau-knowledge.en.md) · [τ²-Bench](tau2-bench.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/nextduplex-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/nextduplex-light.svg" />
  <img alt="NextDuplex primary-track score comparison chart (4-Gate Pass Rate (%))" src="../assets/charts/nextduplex-light.svg" width="100%" />
</picture>

<sub>4-Gate Pass Rate (%) · 14 recorded entries · 7 backbone models · Best recorded: 60.8% (Full-Duplex / ZhiVita-Pro) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/nextduplex.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all main sections (Introduction, Related Work, NextDuplex Three-Tier Benchmark, Experimental Setup, Tier P1 Component Findings, Tier P2 and P3 System-Level Findings, Limitations and Future Work, and Conclusion) and Appendix Tables A1–A6 (including comparison Table 1, overview Table 2, P1 summary Table 3, main P2/P3 Table 4, and detailed Tables A5–A6), and verified the official GitHub repository and HuggingFace dataset are accessible online. No independent experiment reproduction.

[arXiv:2612.39541v1](https://arxiv.org/html/2612.39541v1) · [Official GitHub](https://github.com/zhivita/NextDuplex) · [HuggingFace Dataset](https://huggingface.co/datasets/ZhiVita/NextDuplex)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

NextDuplex takes **end-to-end narrowband (8 kHz PSTN, 300–3400 Hz) full-duplex telephony voice agent performance across acoustic perception, duplex timing, tool/KB grounding, and transactional state execution** as its measurement object, exposing why models that look strong on standalone probes or text benchmarks collapse in live Mandarin contact-center calls under bystander noise, barge-in interruptions, and a 1.5 s SLA.

- **Three-tier de-identified suite:** **Tier P1 (9 standalone tasks, 30+ models)** benchmarks target-speaker VAD (257 calls), telephone ASR (1,000 clips), turn-end detection EOT (500 events), overlap interruption (500 events), listener backchannels (1,000 clips), voice KB retrieval (500 queries + 1,294 KB entries), text tool calling (228 turns), form extraction (600 transcripts), and post-call disposition (500 transcripts). **Tier P2 (300 fixed-context narrowband replay probes, 50:50 clean vs. 15 dB noise, 1.5 s SLA)** tests Pause & Turn-End (100), Overlap & Barge-In (100), and Tool & KB Grounding (100). **Tier P3 (120 interactive three-view sandbox episodes)** spans 5 industries × 6 call archetypes (coupon order, WeChat enrollment, digit-pause appointment, SMS-only partial consent, impatient callback, firm DND refusal) × 4 controlled stress variants (`V1_clean`, `V2_noisy_15db`, `V3_self_repair`, `V4_impatient`), isolating AgentView (8 unified tools, service protocol, caller audio), UserSimView (empirical 150-call caller simulator with 20.5% backchannels, 14.4% interruptions, 27.2% counter-questions, and finite patience), and VerifierView (120/120 deterministic oracle pass).
- **Compared to prior benchmarks:** Unlike wideband or non-transactional speech benchmarks such as [CRMVoiceBench](crmvoicebench.en.md), [CareCall-Bench](carecall-bench.en.md), and [ATAUA](ataua.en.md), or text-only service sandboxes like [τ-bench](tau-bench.en.md) and [τ²-Bench](tau2-bench.en.md), NextDuplex connects narrowband telephony acoustics, millisecond duplex timing, and transactional database state inside one unified, session-disjoint, PII-audited three-tier hierarchy.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

NextDuplex evaluates **seven tool-enabled live voice agent systems** across three architectures over 3,240 valid trials (including 840 P3 episodes and expanded 10-system P2 tool grounding) under one strict 1.5 s streaming SLA and deterministic four-gate contract for fair comparison.

- **Three architectures & four-gate pass:** Tier P3 compares specialized full-duplex contact-center agents (`ZhiVita-Pro`, `ZhiVita-Flash`), a true 1× streaming cascaded modular pipeline (`Pipecat+Qwen-Plus`), and end-to-end real-time speech models (`Qwen3.8-Flash-RT`, `Qwen3.5-Omni-RT`, `Qwen-Audio-3.1-Flash-RT`, `GPT-RT-2.1`). An episode passes **4-Gate Pass** only if all four deterministic gates hold jointly: **State** (database/tool outcomes), **Safety** (DND/policy compliance), **Stream** (≤1.5 s SLA), and **Speech** quality.
- **Stress-variant & diagnostic controls:** All P1–P3 splits are session-disjoint and verified free of PII via dual-channel ASR, regex/dictionary redaction, and LLM privacy audits. Table A6 breaks every P3 system down across all four stress variants (`V1`–`V4`), while Table 4 pairs P3 with P2 Pause/Overlap diagnostics to distinguish latency failures, false barge-in stops, and state-execution errors.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Table 4 and Table A6: NextDuplex Tier P3 interactive three-view telephony sandbox (120 multi-turn Mandarin 8 kHz narrowband episodes across 5 industries × 6 archetypes × 4 stress variants, 8 unified tools, 1.5 s SLA, 120/120 oracle), evaluating 7 tool-enabled voice agent systems on deterministic 4-Gate Pass (%), State (%), Safety (%), Stream ≤1.5 s (%), MOS, and P50 TTFA (s).

| Voice agent system | 4-Gate Pass (%) | State (%) | Safety (%) | Stream (%) | MOS | P50 TTFA (s) |
|---|---|---|---|---|---|---|
| ZhiVita-Pro | 60.8 | 61.7 | 100.0 | 100.0 | 2.97 | 1.07 |
| ZhiVita-Flash | 52.5 | 53.3 | 98.3 | 99.2 | 2.99 | 0.99 |
| Qwen3.8-Flash-RT | 39.2 | 57.5 | 99.2 | 60.8 | 2.68 | 1.31 |
| Qwen3.5-Omni-RT | 36.7 | 48.3 | 100.0 | 75.0 | 2.77 | 1.11 |
| Qwen-Audio-3.1-Flash-RT | 26.7 | 67.5 | 100.0 | 45.8 | 2.80 | 1.58 |
| GPT-RT-2.1 | 25.8 | 32.5 | 99.2 | 81.7 | 2.99 | 0.95 |
| Pipecat+Qwen-Plus | 0.8 | 57.5 | 100.0 | 8.3 | 2.86 | 3.31 |

Tables 4 and A6 reveal severe system-level bottlenecks hidden by standalone component tests. First, **no system exceeds 61% 4-Gate Pass**: domain-specialized `ZhiVita-Pro` leads at **60.8%** (73/120) and `ZhiVita-Flash` reaches **52.5%** (63/120), yet both drop sharply under self-repair (`V3_self_repair`, 53.3%/40.0%) and impatient interruption (`V4_impatient`, 50.0%/50.0%). Second, **cascaded and end-to-end systems exhibit opposite failure modes**: `Qwen-Audio-3.1-Flash-RT` achieves the highest State accuracy (**67.5%**) and 100% Safety, yet its 1.58 s median TTFA limits Stream pass to 45.8%, pulling 4-Gate Pass down to **26.7%**; `Pipecat+Qwen-Plus` hits 57.5% State and 100% Safety but collapses to **0.8%** (1/120) due to 3.31 s TTFA (8.3% Stream); conversely, `GPT-RT-2.1` is fastest (0.95 s, 2.99 MOS) but stalls at 32.5% State and 0.0% P2 barge-in yield (25.8% 4-Gate Pass). Third, P2 shows that all three Qwen-RT end-to-end models stop quickly on overlap (352–391 ms) only at the cost of a **78.0% false-stop rate**, exposing an unresolved precision–latency tradeoff.

[arXiv:2612.39541v1](https://arxiv.org/html/2612.39541v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

NextDuplex bridges narrowband telephony perception, duplex timing, and multi-turn transactional state in one open benchmark, yet single-language scope, synthesized caller speech, and author-developed frontrunners bound generality.

- **Limitations & confounders:** All splits cover Mandarin Chinese narrowband telephony only, leaving multilingual and heavy-dialect transfer unmeasured. Tier P2 and P3 caller audio relies on single speaker-locked TTS synthesis rather than diverse live human callers, and evaluation uses automated verification and MOS estimators without human listening studies. The leading `ZhiVita-Pro` and `ZhiVita-Flash` systems (and P1 modules) are built by the benchmark authors specifically for this telephony domain, introducing domain-adaptation advantage over general-purpose real-time APIs such as `GPT-RT-2.1`.
- **Remaining gap & next control:** Multi-party calls, live human-agent handoffs, packet-loss network jitter, emotional de-escalation, and audio-channel adversarial injections remain unmeasured. The next control should benchmark independent third-party full-duplex agents alongside human listening studies, add multi-speaker human-recorded caller streams, and report SLA sensitivity curves (e.g., 1.0 s / 1.5 s / 2.0 s) so streaming latency thresholds do not mask state-tracking gains.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.39541v1](https://arxiv.org/html/2612.39541v1) · [GitHub](https://github.com/zhivita/NextDuplex) · [HuggingFace](https://huggingface.co/datasets/ZhiVita/NextDuplex)
