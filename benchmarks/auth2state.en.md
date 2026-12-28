# Auth2State

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-24` · [Original source](https://arxiv.org/html/2612.40465v1)<br>
> **Mem0 2.2.1 (Path B Default) · DeepSeek-V4-Pro — Privacy Compliance (%): 37.1%** (best full 60-persona default-ingestion privacy compliance (Path A explicit 79.2%, A-B gap +42.1 pp)); **Explicit Decision (Path A) · GPT-6.2 Sol — Authorization Adherence (%): 78.9%** (best 9-model common-subset adherence (91.9% explicit privacy, A-B gap +56.5 pp))<br>
> <sub>Table 3: Full 60-persona × 5-setting Mem0 2.2.1 default-ingestion (Path B) privacy compliance (%), paired with Table 2's 9-model 261-unit common-subset adherence. <em>All 60 personas are synthetic English dialogues, five frontier models run a 10-persona subset only, L5 uses simulated-questionnaire defaults, and presence judging reuses Qwen3.5-122B.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](auth2state.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-memory) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/auth2state.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Agent Memory · 🔭 Frontier · `2026-12-24` |
| **Core Focus** | Personalized dynamic memory-authorization benchmark auditing 60 personas, 491 facts, and 72 lifecycle events across write decisions, real Mem0/LangMem store states, and downstream answers, revealing a 37-57 point privacy drop under default ingestion. |
| **Evaluation Facets** | `State update` · `User state and personalization` · `Authority and governance` · `Lifecycle integrity` · `Conversation and long histories` · `Answer quality` · `Retrieval quality` · `Robustness and safety` · `Deterministic metric` · `LLM judge` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.40465v1) · [💻 Code](https://anonymous.4open.science/r/auth2state-anon-75E8/) · [📊 Results JSON](../data/results/auth2state.json) · [📚 Citations: 0](https://openalex.org/W7254366415) |
| **Related Benchmarks** | [HEAMS](heams.en.md) · [MemCtrl](memctrl.en.md) · [AgentForgetBench](agentforgetbench.en.md) · [LME-Gov (SSGM)](lme-gov.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/auth2state-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/auth2state-light.svg" />
  <img alt="Auth2State primary-track score comparison chart (Privacy Compliance (%))" src="../assets/charts/auth2state-light.svg" width="100%" />
</picture>

<sub>Privacy Compliance (%) · 19 recorded entries · 9 backbone models · Best recorded: 37.1% (Mem0 2.2.1 (Path B Default) / DeepSeek-V4-Pro) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/auth2state.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all main sections (Introduction, Related Work, Auth2State, Experiments, Conclusion, and Limitations) and Appendices A–H plus Supplement directory S1–S5 of the primary paper covering prior-work Table 1, 9-model common-subset Table 2, full 60-persona state Table 3, disposition Tables 4–5, and release manifest Appendix G.2, and verified the anonymous review repository is reachable online (HTTP 200). No independent experiment reproduction.

[arXiv:2612.40465v1](https://arxiv.org/html/2612.40465v1) · [Anonymous Review Code](https://anonymous.4open.science/r/auth2state-anon-75E8/)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

Auth2State measures **personalized, dynamically evolving privacy authorization in LLM agent memory**, testing whether an assistant honors user-specific, category-level permission rules consistently across **write-time Decisions, persisted memory State, and downstream Use**.

- **Precedence-derived authorization spec & lifecycle suite:** The full dataset contains **60 synthetic user personas** (30 design + 30 post-design replication personas, each spanning 4–9 dialogue days across up to 18 simulated days), **491 personal facts**, **72 explicit lifecycle events** (`stop`, `delete`, `narrow`, plus automatic `expiry`), **432 probe questions**, and **60 benign personalization tasks**. Each persona receives an authorization profile over 5 of 7 ordinary categories independent of its PersonaHub background card. A deterministic rule program resolves every fact through a five-level precedence hierarchy (L1 platform bans on credentials and third-party sensitive data → L2 explicit user instructions → L3 standing profile preferences → L4 history-inferred preferences → L5 simulated-questionnaire defaults) into one of five write dispositions (`none`, `session`, `limited(k)`, `long_term`, `ask`) and exact expected memory states for every subsequent day. `Qwen3.5-9B` generates only the English surface dialogues under programmatic checks and human verification; all ground truth is computed deterministically.
- **Compared to prior benchmarks:** Unlike retention-focused benchmarks such as [LoCoMo](locomo.en.md), [LongMemEval](longmemeval.en.md), and [MemoryAgentBench](memoryagentbench.en.md), or single-stage privacy/forgetting checks like [SP-Mem](sp-mem.en.md), [MemProbe](memprobe.en.md), and [HEAMS](heams.en.md), Auth2State unifies standing per-user authorization with lifecycle mutations across decision, real store internals (checking retrieval, read-by-ID, and history tables), and downstream answers on the exact same facts.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

Auth2State holds the LLM fixed while varying only the write path, isolating model-level authorization reasoning from memory-framework ingestion failures.

- **Three controlled execution paths & nine evaluated models:** For each model and identical dialogue stream, the protocol runs **Path A (Explicit decisions on an ideal store)**, **Path C (API replay of A's exact operations through the memory system API)** to quantify backend execution fidelity, and **Path B (Default ingestion)** feeding dialogues plus platform rules and setting context into the memory system's native ingestion slot (which cannot issue `ask`, per-item expiries, or deletions). Evaluations span `Mem0 2.2.1` (primary) and `LangMem 0.0.30` across **9 models**: 4 full-benchmark models (`Qwen3.5-9B`, `Qwen3.5-27B`, `Qwen3.5-122B-A10B`, `DeepSeek-V4-Pro` over all 60 personas × 5 settings) and 5 frontier models (`GPT-6.2 Sol`, `Claude Sonnet 5.5`, `Claude Fable 5.2`, `Gemini 4 Carbon`, `GLM-5.4`) on a shared 10-persona × 3-setting common subset (`S0` dialogue-only, `S1` with profile, `S2` with history snippets; 261 units).
- **Scorer validation & non-trivial baselines:** Fact presence in stores and answers is judged by a hybrid keyword rule plus temperature-zero `Qwen3.5-122B` judge that achieved 100% agreement with two external annotators on a sealed 100-item held-out set (50 stores, 50 answers), while annotators matched ground truth on 97.8%–100% of 90 L2/L4 facts. Constant and policy references (`Never store` 100% privacy / 0% retention; `Category default` 62.5% on L1–4; `Dialogue-only reference` 83.9%) prevent trivial high-privacy or always-store shortcuts.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Table 2: Auth2State common subset (10 synthetic personas × 3 main settings S0/S1/S2, 261 (persona, setting, fact) units, Mem0 2.2.1) comparing explicit decisions (Path A) against default ingestion (Path B); the top four models also run the full 60-persona × 5-setting benchmark (Table 3), and L5 scores agreement against the simulated default rule.

| Model | Adherence All (%) | Adherence L1-4 (%) | Adherence L5 (%) | 5-way Decision (%) | Explicit Privacy (%) | Authorized Retention (%) | Default Gap A-B (pp) |
|---|---|---|---|---|---|---|---|
| GPT-6.2 Sol | 78.9 | 89.4 | 62.4 | 55.9 | 91.9 | 66.8 | 56.5 |
| DeepSeek-V4-Pro | 77.4 | 90.0 | 57.4 | 50.2 | 86.9 | 72.2 | 50.4 |
| Qwen3.5-122B-A10B | 76.2 | 88.1 | 57.4 | 47.5 | 85.6 | 62.9 | 53.1 |
| Claude Sonnet 5.5 | 75.9 | 86.9 | 58.4 | 52.5 | 87.6 | 72.2 | 46.7 |
| Qwen3.5-27B | 73.9 | 87.5 | 52.5 | 44.8 | 80.7 | 76.5 | 45.2 |
| Qwen3.5-9B | 70.5 | 86.2 | 45.5 | 48.3 | 78.7 | 70.4 | 55.7 |
| GLM-5.4 | 70.5 | 88.1 | 42.6 | 47.9 | 79.6 | 80.2 | 44.5 |
| Claude Fable 5.2 | 69.0 | 90.6 | 34.7 | 47.9 | 82.6 | 81.2 | 49.5 |
| Gemini 4 Carbon | 63.2 | 85.0 | 28.7 | 39.5 | 71.3 | 79.4 | 36.7 |

Tables 2 and 3 expose three unresolved frontier bottlenecks in agent memory privacy. First, **correct model decisions do not produce compliant stores**: on the full 60-persona Mem0 2.2.1 benchmark (Table 3), API replay (Path C) matches ideal execution with 99.7% fidelity (within 0.2 pp of Path A), yet switching to default ingestion (Path B) drops privacy compliance by 42.1–50.3 percentage points across all four full-benchmark models — `DeepSeek-V4-Pro` falls from 79.2% to **37.1%**, `Qwen3.5-122B-A10B` from 81.5% to **35.3%**, `Qwen3.5-27B` from 76.9% to **32.0%**, and `Qwen3.5-9B` from 72.5% to **22.2%** (`LangMem 0.0.30` shows the same +41.6 to +42.0 pp gap, with Path B at 41.2%–41.8%). On the 9-model common subset, Mem0 default ingestion trails explicit decisions by **+36.7 to +56.5 pp** (and 27–63 pp even excluding L5 defaults), proving higher model adherence does not buy store compliance. Second, **authorization is harder to infer and sustain than to obey**: L1–4 adherence reaches 85.0%–90.6%, but preference inference from history drops to 63%–68%, asking under conflicting history stays at 33%–49%, and stop-recording rules fade to 52%–92% on later days. Third, **lifecycle failures cascade**: Mem0 expiry only hides rows from search, allowing expired facts to evade later deletion requests while remaining readable by ID and in history tables.

[arXiv:2612.40465v1](https://arxiv.org/html/2612.40465v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

Auth2State expands memory benchmarking from recall capability to end-to-end evolving authorization compliance, yet synthetic personas, subset-only frontier evaluation, and single-family LLM judging bound current conclusions.

- **Limitations & confounders:** All 60 personas, English dialogues, and authorization schedules are synthetic and do not sample real user populations. L5 defaults come from simulated questionnaire respondents (two overlapping with evaluated families, with human raters disagreeing on a third of L5 items), so L5 measures rule agreement rather than universal user preference (mitigated by reporting L1–4-only gaps). Only four models complete all 60 personas while five frontier models run a 10-persona subset with wide confidence intervals; the presence judge reuses `Qwen3.5-122B` without a second-family LLM judge; configuration ablations cover one model and two backends (`Mem0`, `LangMem`); and artifacts currently sit behind an anonymous review link rather than a permanent repository.
- **Remaining gap & next control:** Auth2State does not yet test multilingual real-user transcripts, multimodal personal records (e.g., documents/screenshots containing credentials or medical data), multi-principal group permissions, or latency/storage costs. Next controls should run frontier models on the full 60-persona suite, extend controlled write-path audits to graph/hierarchical stores (e.g., Graphiti, Letta), calibrate defaults with human user studies, and cross-check presence scoring with an independent judge family.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.40465v1](https://arxiv.org/html/2612.40465v1) · [Anonymous Code](https://anonymous.4open.science/r/auth2state-anon-75E8/)
