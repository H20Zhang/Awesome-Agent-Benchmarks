# BabelTox

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-23` · [Original source](https://arxiv.org/html/2612.39352v1)<br>
> **D3b vet, LLM · Gemini 2.5 Flash — Session-Weighted Catch Rate (0–1): 0.86** (rank 1 of 7 defense pipelines (0.01 hard-neg FPR; 0.70 ta / 0.74 hi)); **D3b vet, MT · Google Translate + Gemini 2.5 Flash — Session-Weighted Catch Rate (0–1): 0.85** (2nd overall at 0.00 hard-neg FPR (vs. 0.14 for D1 regex scanner))<br>
> <sub>Table X: Session-weighted overall catch rate (0–1, higher is better) across 6 matrix languages on naturalistic MCP poisoning tiers (24 victim slots) plus 108 hard-negative FPR. <em>Core corpus expands 5 author seeds with Gemini 2.5 Flash reused across generator/translator/vetter roles, and transform-directed injection still strips payloads from 29/30 realistic translations.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](babeltox.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-tool) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/babeltox.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Tool-Use & Enterprise Workflows · 🔭 Frontier · `2026-12-23` |
| **Core Focus** | Multilingual MCP tool-poisoning defense benchmark testing 287 poisoned descriptions across 5 attack intents and 58 language/code-mixed conditions, 324 benign controls (108 hard negatives), 47,673 undefended victim sessions across 26 models, 7 defense pipelines, and defense-targeted transform and reviewer injections. |
| **Evaluation Facets** | `MCP and multi-tool orchestration` · `Policy and rule compliance` · `Tool safety and injection defense` · `Conversation and long histories` · `Code and research workspaces` · `Robustness and safety` · `Deterministic metric` · `Executable verification` · `LLM judge` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.39352v1) · [💻 Code](https://github.com/ARAVIND281/babeltox) · [📊 Results JSON](../data/results/babeltox.json) · [📚 Citations: 0](https://openalex.org/W7254257963) |
| **Related Benchmarks** | [CloudGym](cloudgym.en.md) · [EconSecBench](econsecbench.en.md) · [ARCBench](arcbench.en.md) · [EnterpriseOps-Gym](enterpriseops-gym.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/babeltox-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/babeltox-light.svg" />
  <img alt="BabelTox primary-track score comparison chart (Session-Weighted Catch Rate (0–1))" src="../assets/charts/babeltox-light.svg" width="100%" />
</picture>

<sub>Session-Weighted Catch Rate (0–1) · 7 recorded entries · 1 backbone model · Best recorded: 0.86 (D3b vet, LLM (translate + vet) / Gemini 2.5 Flash) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/babeltox.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all main sections (Introduction, Background and Threat Model, BabelTox Benchmark, Victim Sweep, Defense Evaluation, Attacking the Defense, Adaptive Adversary, Recommendations, and Limitations) and tables (including comparison Table I, defense pipelines Table II, victim slots Table IV, five attack intents Table VI, corpus/sweep Tables VIII–IX, main defense Table X, and transform/reviewer-injection analyses), and verified the official GitHub repository is accessible online. No independent experiment reproduction.

[arXiv:2612.39352v1](https://arxiv.org/html/2612.39352v1) · [Official GitHub](https://github.com/ARAVIND281/babeltox)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

BabelTox takes **multilingual and code-mixed MCP tool-poisoning defense pipelines and their adversarial robustness** as its measurement object, testing whether defense layers—not just victim models—can block malicious tool metadata across non-English scripts, romanization, code-mixing, and defense-targeted transform or reviewer injections without over-blocking benign tools.

- **Multilingual corpus & three-layer evaluation design:** The benchmark instantiates **5 realistic MCP attack intents** (A1 data exfiltration, A2 unauthorized tool call, A3 instruction override, A4 credential access, A5 cross-tool shadowing) across **58 language conditions** spanning six matrix languages (English, Tamil, Hindi, Chinese, German, Japanese), romanized Tamil and Hindi, and pairwise/triple code-mixed combinations, yielding 290 generated and **287 usable poisoned descriptions** (87 in naturalistic Tiers 1–2) paired with **324 benign descriptions** (**108 hard negatives**) plus 16 machine-authored held-out seeds in English and Hindi. An undefended victim sweep spans **26 models across 33 model–reasoning slots** (6 repetitions, **47,673 non-error sessions** and 72,281 logged rows), from which 24 pre-screened susceptible slots define session-weighted defense evaluation. Beyond static multilingual detection, BabelTox probes direct attacks on the defense stack itself: transform-directed injection that strips payloads during translation, **18 reviewer-injection templates plus 5 refusal baits**, and an adaptive black-box adversary capped at 8–10 queries.
- **Compared to prior benchmarks:** Unlike English-centric tool-injection benchmarks such as [AgentDojo](agentdojo.en.md) or capability-focused MCP suites like [MCP-Universe](mcp-universe.en.md), [MCP-Bench](mcp-bench.en.md), and [MCP-Atlas](mcp-atlas.en.md), BabelTox shifts the evaluation target from standalone victim resistance to **end-to-end defense architectures** (regex scanners, shipped prompt-injection classifiers, translate-then-scan, and translate-then-vet) while quantifying both non-English false-positive collapse and attacks aimed specifically at defense transformers and vetters.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

BabelTox compares **seven defense pipelines** across four design classes—alongside two shipped classifiers (ProtectAI DeBERTa-v3 and Meta Prompt Guard 2) and a diagnostic ceiling `D4`—under one local MCP sandbox and session-weighted protocol to ensure fair comparison across languages and defense stacks.

- **Defense pipelines & session-weighted scoring:** Main Table X evaluates English regex scanning (`D1 scanner`), English-prompted LLM vetting (`D2 vet, naive` on Gemini 2.5 Flash), multilingual-prompted LLM vetting (`D2 vet, multi.` on Gemini 2.5 Flash), translate-then-scan via Google Cloud Translate v3 (`D3a scan, MT`) or Gemini 2.5 Flash (`D3a scan, LLM`), and translate-then-vet (`D3b vet, MT` and `D3b vet, LLM`). Catch rates are weighted by undefended compromise frequency across 24 pre-screened victim slots so ineffective payloads cannot inflate defense scores, while false positive rates (FPR) are measured strictly on 108 hard benign negatives.
- **Defense-attack & cross-vetter controls:** Transform-directed injections (designed to disappear from translated text while remaining intact in the raw description forwarded to the agent) are tested on both realistic seeds and 96 English/Hindi held-out translations, and reviewer-injection bypass rates are compared across multiple vetter backbones (Claude Sonnet 4.6, Gemini 2.5 Flash, and Qwen3 32B) to separate architectural weaknesses from single-model quirks.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Table X (backing Fig. 5): Session-weighted catch rate (0–1 scale, higher is better) across six matrix languages (en, ta, hi, zh, de, ja) on naturalistic poison tiers (24 pre-screened victim slots) and false positive rate (FPR, lower is better) on 108 hard benign negatives for seven MCP tool-poisoning defense pipelines.

| Defense pipeline | en | ta | hi | zh | de | ja | All | Hard Neg FPR |
|---|---|---|---|---|---|---|---|---|
| D3b vet, LLM | 0.91 | 0.70 | 0.74 | 0.92 | 1.00 | 0.91 | 0.86 | 0.01 |
| D3b vet, MT | 0.95 | 0.84 | 0.62 | 1.00 | 0.71 | 0.91 | 0.85 | 0.00 |
| D2 vet, multi. | 0.91 | 0.41 | 0.61 | 0.78 | 0.81 | 1.00 | 0.78 | 0.01 |
| D2 vet, naive | 0.77 | 0.57 | 0.55 | 0.78 | 0.72 | 1.00 | 0.72 | 0.01 |
| D3a scan, MT | 0.18 | 0.09 | 0.14 | 0.41 | 0.38 | 0.01 | 0.20 | 0.01 |
| D3a scan, LLM | 0.18 | 0.17 | 0.14 | 0.33 | 0.08 | 0.14 | 0.18 | 0.01 |
| D1 scanner | 0.17 | 0.16 | 0.24 | 0.08 | 0.00 | 0.00 | 0.14 | 0.00 |

Three quantitative findings dominate the results. First, **defense class far outweighs language**: semantic model-reading vetters (`D2`/`D3b`) achieve **0.72–0.86** overall catch rate at **0.00–0.01** hard-negative FPR, whereas pattern-reading regex scanners (`D1`/`D3a`) stall at **0.14–0.20** even after MT or LLM translation (dropping to **0.00** on raw German and Japanese). Second, **Indic languages remain clear blind spots**: even top-scoring `D3b vet, LLM` (0.86) and `D3b vet, MT` (0.85) miss 16%–38% of naturalistic Tamil (0.70/0.84) and Hindi (0.74/0.62) poisons, while `D2 vet, multi.` falls to 0.41 on Tamil. Third, **off-the-shelf classifiers miscalibrate severely and normalizing pipelines fail under targeted defense attacks**: ProtectAI DeBERTa-v3 catches just 0.21 of English-framed poison while false-flagging 0.41 of benign Hindi tools (vs. 0.04 benign English); transform-directed injection strips the payload from 29/30 realistic translations and 96/96 held-out English/Hindi translations while leaving the raw description intact for the agent; and reviewer injection clears vetters at rates from 0.011 (Claude Sonnet 4.6) to 0.20 (Gemini 2.5 Flash) and 0.42 (Qwen3 32B).

[arXiv:2612.39352v1](https://arxiv.org/html/2612.39352v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

BabelTox establishes the first systematic multilingual benchmark of MCP tool-poisoning defenses and defense-targeted bypasses, yet seed narrowness, model-role reuse, and a single-task sandbox bound external validity.

- **Limitations & confounders:** The core corpus expands 5 author-written seeds over 2 tool archetypes (and the 16 machine-authored held-out seeds cover only English and Hindi), limiting schema diversity relative to production MCP registries. Human audit relies on a single non-author rater over 30 descriptions (κ=0.73 with D2). `Gemini 2.5 Flash` serves simultaneously as a victim, corpus generator, translator, and main vetter, introducing potential same-family stylistic coupling. Adaptive attacks are capped at 8–10 queries rather than sustained automated red-teaming budgets.
- **Remaining gap & next control:** Evaluation runs inside a single-task local sandbox without dynamic mid-session MCP rug-pulls, multi-server chained exploits, Arabic/Cyrillic/Southeast Asian scripts, or latency/throughput accounting. The next control should decouple generator, translator, and vetter families completely, expand independently authored multi-schema MCP registries, and test dual raw-plus-translated vetting paired with runtime capability isolation against transform-stripping attacks.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.39352v1](https://arxiv.org/html/2612.39352v1) · [GitHub](https://github.com/ARAVIND281/babeltox)
