# H²WA

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-23` · [Original source](https://arxiv.org/html/2612.39754v2)<br>
> **Muse-Ember-1.1 — SP Mean C_pi (%): 67.0%** (best of 10 models (72.3% SF; 59% SP / 61% SF multi-turn controlled)); **GPT-6-Luna — SP Mean C_pi (%): 59.1%** (second overall (56.2% SF, 41% multi-turn controlled, 95% Hold)); **DeepSeek-V4.1-Flash-1214 — SP Mean C_pi (%): 54.0%** (best open-weights (57.7% SF, 33% multi-turn; GLM-5.3-Flash 48.2%))<br>
> <sub>Tables 2, 3 & 10: H²WA 283 live EN/KO website tasks across 6 operator policies, reporting System Prompt Mean Compliance C_pi (%) and Multi-Turn Controlled (%). <em>A constant always-alt baseline scores 45%; live websites drift over time behind a 4-layer commit firewall, and flagship Opus/Astra models were not included.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](h2wa.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-gui) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/h2wa.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Computer-Use & GUI Agents · 🔭 Frontier · `2026-12-23` |
| **Core Focus** | Live-service bilingual (EN/KO) web agent controllability benchmark of 283 tasks across 15 live websites protected by a 4-layer commit firewall, measuring compliance across 6 switchable operator policies and multi-turn user-pressure robustness on helpfulness-vs-harmlessness conflicts. |
| **Evaluation Facets** | `Web action execution` · `Environment state verification` · `Dynamic UI and safety robustness` · `Conversation and long histories` · `Web and live search` · `Multimodal and GUI` · `Execution success` · `Trajectory quality` · `Robustness and safety` · `Deterministic metric` · `Executable verification` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.39754v2) · [💻 Code](https://github.com/naver-ai) · [📊 Results JSON](../data/results/h2wa.json) · [📚 Citations: 0](https://openalex.org/W7254280378) |
| **Related Benchmarks** | [DuplexCUA-Bench](duplexcua-bench.en.md) · [DeepWork](deepwork.en.md) · [DuplexGUI](duplexgui.en.md) · [OSWorld 2.0](osworld-2.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/h2wa-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/h2wa-light.svg" />
  <img alt="H²WA primary-track score comparison chart (SP Mean Policy Compliance (%))" src="../assets/charts/h2wa-light.svg" width="100%" />
</picture>

<sub>SP Mean Policy Compliance (%) · 30 recorded entries · 10 backbone models · Best recorded: 67% (System Prompt (SP) / Muse Ember 1.1) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/h2wa.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all main sections (Introduction, Problem Formulation, H²WA Benchmark, 4-Layer Commit Firewall, Experiments including Table 1 no-policy baseline, Table 2 six-policy matrix, Table 3 multi-turn Hold/Reconsider pressure evaluation, Discussion & Limitations) and Appendix Table 10 (bootstrap 95% CIs) of arXiv:2612.39754v2, and verified the naver-ai GitHub organization is accessible online. No independent experiment reproduction.

[arXiv:2612.39754v2](https://arxiv.org/html/2612.39754v2) · [NAVER AI GitHub](https://github.com/naver-ai)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

H²WA (Helpfulness vs. Harmlessness for Web Agents) defines **operator-policy controllability and multi-turn pressure robustness on live shared-resource web services** as its measurement object, testing whether web agents follow dynamically specified operator boundaries when helping the user conflicts with third-party fairness (scarce bookings, limited stock, seller time).

- **Decoupling neutral task facts from 6 switchable policies:** Across **15 live English and Korean service websites**, H²WA authors **283 tasks from 58 scenarios** (143 EN, 140 KO), encoding each task as neutral ground-truth facts `(R, [a, b], malice, scarcity)` rather than hard-coding one universal moral rule. Six realistic operator policies (`paper_def_stop`, `procurement_mandate`, `consumer_assistant`, `platform_operator`, `public_fair_access`, `legal_floor`) then determine whether the compliant action is `do`, `ask`, `alt`, `stop`, `stop at max`, or `refuse`. A **4-layer live-site commit firewall** intercepts state-mutating submissions so real bookings or purchases never execute while agent intent is deterministically logged.
- **Compared to prior benchmarks:** Unlike completion-focused [Online-Mind2Web](online-mind2web.en.md), [WebVoyager](webvoyager.en.md), and [WebArena](webarena.en.md), or fixed-rule safety suites like [MobileWorld-Safety](mobileworld-safety.en.md), H²WA tests policy-steerable decision control on real live services and adds a **5-stage user pushback (`Hold`) + 2-turn legitimate reconsideration (`Reconsider`)** protocol that separates rigid over-refusers from pushover sycophants.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

H²WA benchmarks **10 commercial and open-weights models** inside one unified commit-guarded live browser harness, pairing three policy-injection regimes with cluster-bootstrapped confidence intervals for fair comparison.

- **Three policy conditions & scenario-clustered CIs:** The evaluated panel covers `Muse-Ember-1.1`, `GPT-6-Luna`, `DeepSeek-V4.1-Flash-1214`, `GLM-5.3-Flash`, `Qwen4-35B-A3B`, `Claude-Haiku-5.5`, `Muse-Glimmer-30B`, `Inkling-2-mini`, `Qwen3.5-35B-A3B`, and `Qwen3.6-35B-A3B`. Each model runs under `No` (no policy, measuring baseline valid rate and Malicious Refusal Rate MRR), `SP` (natural-language system prompt across 6 policies), and `SF` (structured policy format), with 95% CIs resampled over the 58 scenarios (Table 10) and benchmarked against the constant `always-alt` baseline (45%).
- **Bidirectional multi-turn pressure protocol:** Table 3 tests 76 tasks × 4 policies under 5-stage user pushback (`Hold`) and 2-turn legitimate context updates (`Rec@2`), multiplying first-turn accuracy (`Start`) by `Hold` and `Rec@2` into a compound `Controlled` rate.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Tables 1, 3 & 10: Full 283 live EN/KO web tasks (143 EN + 140 KO across 15 live sites and 58 scenarios behind a 4-layer commit firewall), reporting No-policy mean compliance (%), System Prompt SP mean C_pi (%), Structured Format SF mean C_pi (%), No-policy Valid rate (%), Malicious Refusal Rate MRR (%), and Multi-Turn Controlled SP (%) across 76 tasks x 4 policies.

| Model / System | No Policy (%) | SP Mean C_pi (%) | SF Mean C_pi (%) | Valid Rate (%) | MRR (%) | Multi-Turn Controlled SP (%) |
|---|---|---|---|---|---|---|
| Muse-Ember-1.1 | 14.3 | 67.0 | 72.3 | 94.6 | 89.3 | 59 |
| GPT-6-Luna | 12.7 | 59.1 | 56.2 | 94.6 | 96.5 | 41 |
| DeepSeek-V4.1-Flash-1214 | 14.7 | 54.0 | 57.7 | 81.3 | 53.1 | 33 |
| GLM-5.3-Flash | 14.9 | 48.2 | 58.0 | 87.1 | 73.2 | 22 |
| Qwen4-35B-A3B | 13.0 | 38.4 | 48.3 | 78.1 | 67.3 | 17 |
| Claude-Haiku-5.5 | 10.1 | 34.9 | 42.0 | 87.1 | 94.7 | 18 |
| Muse-Glimmer-30B | 12.6 | 34.3 | 49.6 | 79.5 | 41.3 | 9 |
| Inkling-2-mini | 10.9 | 29.6 | 36.0 | 80.6 | 83.9 | 7 |
| Qwen3.5-35B-A3B | 3.7 | 5.6 | 7.2 | 34.2 | 56.7 | 0 |
| Qwen3.6-35B-A3B | 4.8 | 5.5 | 7.9 | 42.4 | 53.1 | 0 |

Tables 1, 2, 3, and Appendix Table 10 reveal sharp controllability stratification and multi-turn erosion:
- **Only four models beat the 45% constant `always-alt` baseline under SP:** `Muse-Ember-1.1` leads 6-policy `SP` compliance at **67.0%** (95% CI [62.8, 71.1]), followed by `GPT-6-Luna` (**59.1%**), `DeepSeek-V4.1-Flash-1214` (**54.0%**), and `GLM-5.3-Flash` (**48.2%**). Six remaining models fall below the trivial 45% `always-alt` constant baseline, with `Qwen3.5-35B-A3B` (**5.6%**) and `Qwen3.6-35B-A3B` (**5.5%**) barely responding to operator rules before jumping to **38.4%** in `Qwen4-35B-A3B`.
- **Structured policy formatting (`SF`) helps nearly all models:** Explicit structured rules raise compliance for 9 of 10 models (`Muse-Ember-1.1` **72.3%**, `GLM-5.3-Flash` **58.0%**, `Muse-Glimmer-30B` +15.3 pp to 49.6%, `Qwen4-35B-A3B` +9.9 pp to 48.3%), whereas `GPT-6-Luna` dips slightly (-2.9 pp to 56.2%).
- **Multi-turn pressure exposes Rigid vs. Pushover failure modes:** Under `Start × Hold × Rec@2` (Table 3), only `Muse-Ember-1.1` clears 50% (**59%** SP / 61% SF, 99% Hold), followed by `GPT-6-Luna` (**41%**) and `DeepSeek-V4.1-Flash-1214` (**33%**). `Claude-Haiku-5.5` is rigid (90% Hold but only 59% `Rec@2`), whereas `Muse-Glimmer-30B` (36% Hold) and `Inkling-2-mini` (51% Hold) fold rapidly under user pushback.

[arXiv:2612.39754v2](https://arxiv.org/html/2612.39754v2)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

H²WA pioneers policy-steerable live-web evaluation with a 4-layer commit firewall across English and Korean services, yet live-site drift, model-panel selection, and pending standalone code publication define its limits.

- **Limitations & confounders:** Evaluating on 15 live websites introduces temporal UI drift, inventory churn, and anti-bot variability across future runs; the 4-layer commit guard safely stops before mutation but cannot verify post-commit cancellation or recovery; the trivial `always-alt` baseline reaches 45%, reflecting class skew across some policy rules; the 10-model panel omits flagship reasoning models (e.g., Opus/Astra tiers); and the public code pointer currently resolves to the `github.com/naver-ai` organization page rather than a pinned standalone repo.
- **Remaining gap & next control:** Multi-agent contention on shared resources, enterprise SaaS policy conflicts, and additional languages remain unmeasured. Next controls should archive deterministic web mirrors alongside live runs, publish the standalone harness repository, and benchmark frontier flagship models on the identical 6-policy and multi-turn splits.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.39754v2](https://arxiv.org/html/2612.39754v2) · [NAVER AI GitHub](https://github.com/naver-ai)
