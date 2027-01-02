# SafeSight Fresh Bug-Fix

<!-- RELEASE-REFERENCE:START -->
> **Best at release (not yet verified)** · `Benchmark recorded date: 2026-12-28` · [Original source](https://github.com/safesightanalytics/safesight-agent)<br>
> <sub>A best result tied to a model, metric, and protocol in the initial release has not yet been verified. No substitution from a live board, a single baseline, or a later paper; unknown is neither zero nor a claim that the authors reported no results.</sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](safesight-fresh-bug-fix.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-coding) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/safesight-fresh-bug-fix.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Coding & SWE Agents · 🔭 Frontier · `2026-12-28` |
| **Core Focus** | Can an agent repair a recently reported bug without breaking existing behavior? |
| **Evaluation Facets** | `Issue resolution and patching` · `Debugging and defect repair` · `Multi-language engineering` · `Code and research workspaces` · `Execution success` · `Executable verification` |
| **Primary Artifacts** | [💻 Code](https://github.com/safesightanalytics/safesight-agent) · [📦 Data](https://huggingface.co/datasets/safesightanalytics/safesight-fresh-bugfix-leaderboard) · [🏆 Leaderboard](https://huggingface.co/spaces/safesightanalytics/safesight-fresh-bugfix-leaderboard) · [📊 Results JSON](../data/results/safesight-fresh-bug-fix.json) |
| **Related Benchmarks** | [SWE-bench Multilingual](swe-bench-multilingual.en.md) · [GameSWE](gameswe.en.md) · [PatchBench](patchbench.en.md) · [SWE-bench-Live](swe-bench-live.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- EVIDENCE:reading:START -->
## Sources

Reviewed the linked evaluation protocol and reported results. No independent rerun. [safesight-agent 0.2.0](https://github.com/safesightanalytics/safesight-agent/blob/2768354872f00739f26eb691f4cf2c95ecf41ad6/docs/leaderboards-report.md)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## What the agent does

Start from the commit before a real bug fix and submit a patch. Hidden regression tests check the repair, while existing tests check that other behavior survives.

Like SWE-bench Live, this uses recent repository tasks. Each monthly slice has its own score. The agent can search, edit and run shell commands. At the turn limit the harness submits the current diff. The grader removes test edits, applies the hidden tests and requires all designated failing and passing tests to pass.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation setup

The December slice covers 25 repositories and four languages. The selected fixes merged December 10–27. The reference patches solved all 30 tasks and empty patches solved none. The published model run averaged 29.93 turns.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:results:START -->
## Reported results

[SafeSight Fresh Bug-Fix (monthly coding)](https://github.com/safesightanalytics/safesight-agent/blob/2768354872f00739f26eb691f4cf2c95ecf41ad6/docs/leaderboards-report.md) · December 2026, 30 tasks, 30 model turns per task, harness 0.2.0.

| Configuration | Resolved (%) |
|---|---:|
| gemini-3.8-flash | 50.0 |
<!-- EVIDENCE:results:END -->

<!-- EVIDENCE:limitations:START -->
## Remaining gap

Go accounts for 12 of the 15 successes and 14 of the 30 tasks. A shift in language mix could move next month’s score without any model change. Compare on identical slices with matching budgets. Recent merges reduce exposure risk but cannot establish training-data absence.
<!-- EVIDENCE:limitations:END -->
