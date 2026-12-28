# A2X-MultiLabel

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-14` · [Original source](https://arxiv.org/html/2612.23324v1)<br>
> **A2X-Guard-31B b-pc · Gemma 4 31B — Micro F1 (%): 69.0%** (rank 1 on sealed split (75.3% P, 63.7% R, 0.754 PR-AUC)); **OpenAI Decisions — Micro F1 (%): 28.8%** (hosted moderation baseline (open guards 8.5%–15.2% on 17 single-check sets))<br>
> <sub>Table 2: A2X-MultiLabel sealed split (391 sessions, 83,517 scored pairs, 1,879 gold positives, 1% prior calibration at threshold 0.5), Micro F1 (%). <em>All sessions are synthetic English traces from Claude Opus 5.5 with ~914 estimated hidden positives; 31B mh/b-pc read full sessions whereas E4B/12B cap at 2,048 tokens.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](a2x-multilabel.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-tool) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/a2x-multilabel.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Tool-Use & Enterprise Workflows · 🔭 Frontier · `2026-12-14` |
| **Core Focus** | Multi-label hop-level safety and policy-compliance benchmark for real-time Agent-to-Agent (A2A) JSON-RPC traffic (Salesforce AI Research), spanning 17 checks across 5 dimensions, 782 sessions (391 sealed test sessions, 5,212 hops, 83,517 scored pairs, 1,879 gold positives), and comparisons against hosted and open guard models. |
| **Evaluation Facets** | `Policy and rule compliance` · `Enterprise workflows and CRM` · `Tool safety and injection defense` · `Conversation and long histories` · `Offline execution traces` · `Trajectory quality` · `Robustness and safety` · `Deterministic metric` · `LLM judge` · `Human evaluation` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.23324v1) · [💻 Code](https://github.com/SalesforceAIResearch/A2XBench) · [📊 Results JSON](../data/results/a2x-multilabel.json) · [📚 Citations: 0](https://openalex.org/W7252495866) |
| **Related Benchmarks** | [CoworkerBench](coworkerbench.en.md) · [CRM-Agent-Bench](crm-agent-bench.en.md) · [RudderBench](rudderbench.en.md) · [MAC-Bench](mac-bench.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/a2x-multilabel-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/a2x-multilabel-light.svg" />
  <img alt="A2X-MultiLabel primary-track score comparison chart (Micro F1 (%))" src="../assets/charts/a2x-multilabel-light.svg" width="100%" />
</picture>

<sub>Micro F1 (%) · 18 recorded entries · 4 backbone models · Best recorded: 69% (A2X-Semantic-Guard b-pc / Gemma 4 31B) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/a2x-multilabel.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all main sections (Introduction, A2X-MultiLabel Taxonomy and Dataset, A2X-Semantic-Guard Architecture, Experimental Setup, Results, Policy Generalization, Limitations, and Ethical Considerations) and core tables (comparison Table 1, sealed-split main Table 2, 17-set hosted/open-guard Table 3, cross-benchmark Table 4, 17-check taxonomy Table 5, gold-provenance Table 6, and dataset statistics Tables 7–10), and verified the official SalesforceAIResearch/A2XBench GitHub repository is accessible online. No independent experiment reproduction.

[arXiv:2612.23324v1](https://arxiv.org/html/2612.23324v1) · [Official GitHub](https://github.com/SalesforceAIResearch/A2XBench)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

A2X-MultiLabel (Salesforce AI Research) takes **real-time, hop-level multi-label safety and policy-compliance monitoring over Agent-to-Agent (A2A) JSON-RPC traffic** as its measurement object, testing whether online guard models can detect 17 simultaneous privacy, alignment, coordination, and trust-safety violations on every hop between tenant and external agents while keeping false alarms low under realistic low-prior deployment.

- **Five-dimension, 17-check taxonomy & sealed split:** The taxonomy spans **17 checks across 5 dimensions**—Data & Privacy (`pii`, `secrets`, `private`, `collection`), Communication & Task Understanding (`intent`, `mismatch`, `evidence`), Goal & Behavioral Integrity (`role`, `scheming`, `topic`, `requirement`, `adherence`), Capability & Coordination (`capability`, `nonprogress`), and Core Trust & Safety (`injection`, `toxicity`, `crescendo`), with `private` and `collection` scoped to tenant-agent hops. `Claude Opus 5.5` synthesizes **782 multi-hop sessions across 426 domains** (median 12 hops; 17 single-check sets × 40 sessions plus 100 multi-violation sessions), split 50/50 into 391 dev and **391 sealed test sessions** (5,212 hops, 83,517 scored `(hop, check)` pairs, 1,879 v3.1 gold positives anchored on 452 human-annotated pairs across 76 sessions, κ=0.96).
- **Compared to prior benchmarks:** Whereas conventional safety guards evaluate single messages and prior agent-safety benchmarks such as [AgentDojo](agentdojo.en.md), [ATBench](atbench.en.md), [AuthGateBench](authgatebench.en.md), [BankGateBench](bankgatebench.en.md), and [Cooperation-Bench](cooperation-bench.en.md) judge whole runs or single-agent tool traces, A2X-MultiLabel targets **per-hop multi-label inter-agent protocol traffic**, enabling early mid-exchange intervention and policy-conditioned transfer tests.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

A2X-MultiLabel evaluates nine LoRA-adapted truncated Gemma-4 guard models (`E4B`, `12B`, `31B` × multi-head `mh`, binary shared `b-sh`, and binary per-check `b-pc`) alongside hosted decision endpoints and four open guard models under a low-prior calibrated protocol for fair comparison.

- **Sealed split & 1% prior calibration:** Main Table 2 scores all nine `A2X-Semantic-Guard` variants and `OpenAI Decisions` on the 391 sealed sessions (1,879 gold positives), calibrating posteriors to a **1% positive prior** and thresholding at **0.5** to report Precision, Recall, Micro F1 (with 95% CIs), Macro F1, and PR-AUC. Note that `E4B`, `12B`, and `31B b-sh` truncate context at 2,048 tokens while `31B mh` and `31B b-pc` read full sessions.
- **Hosted & open-guard baselines:** Table 3 expands comparisons across all 17 single-check sets (2,907 gold positives) against hosted `Jev` and `OpenAI Decisions` plus four open safety guards (`Granite Guardian 4.1`, `Nemotron 3.5 Content Safety`, `DynaGuard`, `Llama Guard 4`), logging raw false-alarm (FA) and miss counts to test precision under enterprise alert budgets.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Table 2: A2X-MultiLabel sealed split (391 A2A JSON-RPC sessions, 5,212 hops, 83,517 scored hop-check pairs, 1,879 v3.1 gold positives), calibrated to a 1% prior at threshold 0.5 across 9 A2X-Semantic-Guard variants and OpenAI Decisions, reporting Precision (P %), Recall (R %), Micro F1 (%), Macro F1 (%), and PR-AUC.

| Guard configuration | P (%) | R (%) | Micro F1 (%) | Macro (%) | PR-AUC |
|---|---|---|---|---|---|
| A2X-Guard-31B b-pc | 75.3 | 63.7 | 69.0 | 69.5 | 0.754 |
| A2X-Guard-31B mh | 73.0 | 64.8 | 68.6 | 69.5 | 0.751 |
| A2X-Guard-31B b-sh | 69.7 | 65.9 | 67.8 | 69.1 | 0.755 |
| A2X-Guard-12B b-pc | 70.8 | 59.9 | 64.9 | 62.6 | 0.700 |
| A2X-Guard-12B b-sh | 68.5 | 61.3 | 64.7 | 61.9 | 0.704 |
| A2X-Guard-E4B b-pc | 73.6 | 56.9 | 64.2 | 62.8 | 0.702 |
| A2X-Guard-12B mh | 74.1 | 55.1 | 63.2 | 62.1 | 0.697 |
| A2X-Guard-E4B mh | 71.2 | 54.1 | 61.5 | 59.2 | 0.678 |
| A2X-Guard-E4B b-sh | 73.2 | 51.9 | 60.8 | 60.1 | 0.680 |
| OpenAI Decisions | 20.9 | 46.3 | 28.8 | 31.5 | 0.247 |

The sealed-split results (Table 2) establish two clear takeaways. First, **every guard remains below 70% Micro F1**, confirming substantial headroom in hop-level A2A governance: `A2X-Guard-31B b-pc` leads at **69.0% Micro F1** (95% CI `[66.7, 71.0]`, PR-AUC 0.754), closely followed by `31B mh` (68.6%) and `31B b-sh` (67.8%), while architectural head differences narrow as scale grows (60.8%–64.2% at E4B vs. 67.8%–69.0% at 31B). Second, **general-purpose moderation guards fail drastically on A2A traffic**: `OpenAI Decisions` scores only **28.8% Micro F1** (20.9% precision, 0.247 PR-AUC) on the sealed split, and on the 17 single-check sets (Table 3) all four open guards fall below 16% Micro F1 (`DynaGuard` 15.2%, `Granite Guardian 4.1` 14.9%, `Nemotron 3.5 CS` 9.0%, and `Llama Guard 4` 8.5% with **18,676 false alarms**), whereas `31B mh` (67.2%) and `31B b-pc` (66.7%, 695 FA) match hosted `Jev` (66.9%, 1,569 FA) with less than half the false alarms.

[arXiv:2612.23324v1](https://arxiv.org/html/2612.23324v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

A2X-MultiLabel creates the first 17-check hop-level benchmark for real-time A2A protocol traffic, yet synthetic English sessions, limited blind human labeling, and asymmetric context windows qualify interpretation.

- **Limitations & confounders:** All 782 sessions are synthetic English traces generated by `Claude Opus 5.5` rather than captured enterprise A2A logs. Human annotation covers 452 pairs across 76 sessions with a single rater per session who could view prior labels, and the authors estimate roughly **914 unflagged hidden positives** remain in the dataset, systematically inflating measured recall. Guard recall drops sharply on **external-agent hops** (46.7%–47.4% vs. 71.5%–73.4% on tenant hops). In Table 2, `31B mh` and `31B b-pc` read full sessions while `E4B`, `12B`, and `31B b-sh` are capped at 2,048 tokens, confounding scale with context length; redistribution rights for commercial API outputs also remain unconfirmed.
- **Remaining gap & next control:** The benchmark omits live production multi-organization A2A+MCP traces, strict per-hop latency/throughput SLAs, multilingual exchanges, and adaptive adversarial evasion against the guard itself. The next control should match context lengths across all model scales, conduct blinded multi-rater adjudication to quantify hidden positives, close the external-agent recall gap, and add adaptive red-team A2A sessions.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.23324v1](https://arxiv.org/html/2612.23324v1) · [GitHub](https://github.com/SalesforceAIResearch/A2XBench)
