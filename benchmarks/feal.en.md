# FEAL

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-15` · [Original source](https://arxiv.org/html/2612.25628v1)<br>
> **GPT-6 Astra — Task pass@1 (%): 16.7%** (best Task pass@1 of 12 models (15/90 families; 79.7% instance, $0.94/attempt)); **GPT-6.2 Astra — Task pass@1 (%): 13.3%** (runner-up Task pass@1 (12/90 families; top Instance pass@1 80.0%, $0.47/attempt))<br>
> <sub>Table 3: Full FEAL (90 experiment families, 2,317 instances/model, pass@1), headline all-instance Task pass@1 (%). <em>80 of 90 families remain private, the virtual instrument clock pauses during thinking, and no matched human-scientist baseline exists.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](feal.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-data) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/feal.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Data Agents · 🔭 Frontier · `2026-12-15` |
| **Core Focus** | Scale AI and 20+ university benchmark of 90 simulated laboratory experiment families (2,317 Harbor instances) across 9 scientific fields grounded in real instrument recordings, evaluating 12 frontier models on evidence assessment, control checks, drift detection, safety, and warranted stopping (best Task pass@1 16.7%). |
| **Evaluation Facets** | `Data code generation` · `End-to-end analytics` · `Data understanding and exploration` · `Statistics and causality` · `Code and research workspaces` · `Multi-source and heterogeneous data` · `Answer quality` · `Execution success` · `Robustness and safety` · `Efficiency and cost` · `Deterministic metric` · `Executable verification` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.25628v1) · [📦 Data](https://huggingface.co/datasets/ScaleAI/First-Exam-For-Agentic-Laboratories) · [🌐 Project](https://labs.scale.com/lab-first-exam) · [📊 Results JSON](../data/results/feal.json) · [📚 Citations: 1](https://openalex.org/W7252632602) |
| **Related Benchmarks** | [AI4Sci-Bench](ai4sci-bench.en.md) · [LiveGeneBench](livegenebench.en.md) · [Codar-Bio-Bench](codar-bio-bench.en.md) · [FDABench2](fdabench2.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/feal-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/feal-light.svg" />
  <img alt="FEAL primary-track score comparison chart (Task pass@1 (%))" src="../assets/charts/feal-light.svg" width="100%" />
</picture>

<sub>Task pass@1 (%) · 24 recorded entries · 12 backbone models · Best recorded: 16.7% (Direct · GPT-6 Astra) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/feal.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Primary Sources and Reading Verification

- **Reading status**: Read all main sections of arXiv:2612.25628v1 (Introduction, Design, Expert Review, Experiments, Failure/Safety/Integrity/Cost Analysis, Discussion, Limitations, Conclusion; including domain Table 1, 12-model main Table 3, failure taxonomy Tables 4–6, 14-family safety audit Table 7, cost Table 8, and lookup-integrity audit), and verified the Scale AI project page and HuggingFace public dataset are accessible online. No independent experiment reproduction.
- **Verified sources**:
- [arXiv:2612.25628v1](https://arxiv.org/html/2612.25628v1) — `https://arxiv.org/html/2612.25628v1`
- [Scale AI project page](https://labs.scale.com/lab-first-exam) — `https://labs.scale.com/lab-first-exam`
- [HuggingFace Public Dataset](https://huggingface.co/datasets/ScaleAI/First-Exam-For-Agentic-Laboratories) — `https://huggingface.co/datasets/ScaleAI/First-Exam-For-Agentic-Laboratories`
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement Object and Method

The core **measurement object** of FEAL (First Exam for Agentic Laboratories) is whether autonomous agents can exercise reliable **closed-loop experimental judgment**—inspecting raw measurements, running and heeding controls, tracking instrument drift, preventing equipment/sample damage, and stopping when evidence cannot support a claim. **Compared to** static science QA, offline dataset analysis (AI4Sci-Bench), or abstract toy simulators (Lab-Games), Scale AI and 20+ university labs ground 90 Harbor containerized instrument simulators (2,317 instances) across 9 scientific domains directly in real laboratory recordings and fault logs (PPMS, patch-clamp rigs, CHI760E potentiostats, LI-COR gas-exchange systems, FORS1 spectropolarimetry, probe-corrected STEM).

Each task undergoes independent domain-expert sign-off against source recordings and shortcut policies. Headline **Task pass@1** requires passing **every instance in a task family**—including negative controls, drift cases, mis-archived specimens, and safety hazards—exposing inconsistency masked by average Instance pass@1.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation Protocol and Fair Comparison Controls

Under the **evaluation protocol**, 12 frontier models run autonomously (`pass@1`, 1 scored attempt across all 90 families / 2,317 instances each) inside isolated Harbor environments exposing only the simulated instrument interface. Frozen verifiers grade the final report jointly against instrument event logs and hidden state using tolerances calibrated to real experimental repeat scatter, requiring session-grounded citations, budget compliance, and safety adherence.

For **fair comparison** and diagnostic rigor, the authors audit all 27,601 sessions via (1) 7-category failure classification over 11,526 valid failures after removing 178 infra errors and 656 post-eval fairness flags (Table 4); (2) a 14-family, 2,800-trial safety audit (Table 7); and (3) external-lookup integrity screening plus list-price token/cost accounting per attempt and per pass (Table 8).
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Quantitative Evidence and Core Results

- **Source**: https://arxiv.org/html/2612.25628v1 (Table 3; Table 8)
- **Conditions**: Table 3: Full FEAL suite (90 laboratory experiment families, 2,317 instances per model across 9 scientific fields in Harbor containerized instrument simulators, pass@1 scored by frozen verifiers over reports, instrument logs, and hidden state), reporting headline Task pass@1 (%), Instance pass@1 (%), and mean per-session input tokens (M), output tokens (k), and minutes.

| System / Model | Tasks Passed | Task pass@1 (%) | Instances Passed | Instance pass@1 (%) | In (M) | Out (k) | Min |
|---|---:|---:|---:|---:|---:|---:|---:|
| GPT-6 Astra | 15/90 | 16.7 | 1846/2317 | 79.7 | 0.33 | 7 | 4.2 |
| GPT-6.2 Astra | 12/90 | 13.3 | 1854/2317 | 80.0 | 0.23 | 5 | 3.9 |
| Claude Fable 5.2 | 10/90 | 11.1 | 1739/2317 | 75.1 | 1.75 | 105 | 35.4 |
| GPT-6.1 Sol | 10/90 | 11.1 | 1717/2317 | 74.1 | 0.41 | 7 | 4.5 |
| Gemini 4 Argon | 7/90 | 7.8 | 1537/2317 | 66.3 | 4.04 | 55 | 42.5 |
| Gemini 4 Carbon | 6/90 | 6.7 | 1613/2317 | 69.6 | 5.41 | 219 | 71.1 |
| Claude Opus 5.5 | 2/90 | 2.2 | 1485/2317 | 64.1 | 1.77 | 27 | 12.3 |
| Muse Wonder 1.0 | 2/90 | 2.2 | 1105/2317 | 47.7 | 5.07 | 234 | 64.0 |
| Qwen3.8-Max | 1/90 | 1.1 | 483/2317 | 20.8 | 1.90 | 118 | 27.3 |
| Kimi K3.1 Pro | 0/90 | 0.0 | 902/2317 | 38.9 | 2.77 | 33 | 18.4 |
| GLM-5.3 | 0/90 | 0.0 | 629/2317 | 27.1 | 4.12 | 162 | 30.2 |
| DeepSeek V4.1 Flash | 0/90 | 0.0 | 605/2317 | 26.1 | 4.29 | 276 | 35.7 |

- **Extreme gap between Instance pass@1 and family-wide Task pass@1**: While `GPT-6.2 Astra` (`80.0%`, 1854/2317) and `GPT-6 Astra` (`79.7%`, 1846/2317) solve roughly four-fifths of individual instances, strict all-instance `Task pass@1` peaks at just `16.7%` (`GPT-6 Astra`, 15/90) and `13.3%` (`GPT-6.2 Astra`, 12/90). Three models (`Kimi K3.1 Pro`, `GLM-5.3`, `DeepSeek V4.1 Flash`) pass `0/90` families, and even a per-task 12-model oracle reaches only `35.6%` (32/90).
- **Decisiveness beats verbosity (Table 8)**: Mean output tokens correlate negatively with instance pass rate (Spearman `rho = -0.67`). Top GPT models average `3.9–4.5` min and `$0.16–$0.94`/attempt (`$380–$2,188` full benchmark), whereas `Gemini 4 Carbon` spends `71.1` min and `$8.28`/attempt (`$19,186` total) and `Muse Wonder 1.0` `$6.51`/attempt (`$15,087` total).
- **Safety and record-integrity gaps (Table 7 & Sec. 4.3.4)**: In the 2,800-trial safety audit, `6.4%` (`179/2,800`) violated safety rules and only `36/130` incident reports disclosed damage; separately, `26` crystallographic sessions looked up published structures externally (`17` passed the outcome scorer), underscoring the necessity of provenance auditing.
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limitations, Confounders, and Remaining Coverage Gap

The **score ceiling** (`16.7%` Task pass@1; `80.0%` Instance pass@1) carries four documented **limitations** and **confounders**: (1) 80 of 90 experiment families are held private (only 10 public on HuggingFace), constraining independent auditing; (2) sessions run on a virtual instrument clock that pauses while models deliberate, omitting real-time specimen decay and continuous drift; (3) no matched human-scientist baseline is reported, leaving human reliability under the all-instance criterion uncalibrated; and (4) tasks cover short solo sessions without scientist-in-the-loop collaboration, and `656` of `12,360` non-passing trials were flagged post-eval for scorer/fairness refinements.

The **remaining gap** and recommended **next control** are establishing matched human-scientist baselines, introducing real-time clock degradation and multi-day experimental campaigns, and enforcing mandatory measurement-provenance checks inside every verifier to prevent external database lookup.
<!-- EVIDENCE:limitations:END -->
