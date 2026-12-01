# Decision rules fixed before running

Copied from `plans/paper-notes.md` in the EvoSynth repository. Each rule was written down
before the runs it judges; the outcome was added afterwards.

## Confirmation run (fixed 2026-11-30, before running)

The ablation (results_v3/ablation, seeds 0-2) picked out one setting after looking at the results:
`engine.tier_split = "random"` beat the default (stratified) on 9/0/3 tasks, +0.35 points, −37 % compute,
not significant after Holm (p 0.59). Because it was chosen after looking, it is tested again on fresh seeds.

- Plan `v3-confirm`: all 12 tasks, seeds 5-9 (never run before), EvoSynth default, tier_random, cost
  (the new default chosen by the user), cost + tier_random. Folder results_v3/confirm.
- Primary test (one test, no correction): tier_random vs default, two-sided Wilcoxon signed-rank over
  the 12 tasks on seed means of the selected test score, alpha 0.05.
- Secondary (reported, not decisive): cost + tier_random vs cost, same test; change of total cost and
  overtuning.
- Decision rule: the random tier split becomes the default only if the primary test is significant AND
  the mean change is positive. Otherwise the paper reports it as an exploratory, unconfirmed finding and
  the default stays stratified.

## Compute replication on fresh seeds (fixed 2026-12-01, before running)

The Phase 8 claim check (per-task statistics instead of medians pooled over tasks) left one compute claim
standing on seeds 0-4: cost-aware EvoSynth (`evosynth__cost`) uses less total compute than DE alone
(per-task geometric-mean ratio 0.77, lower on 11/12 tasks, Wilcoxon p = 0.001) at the same test score
(7/5 tasks, p = 0.62). It was found after looking at the data, so it is re-tested on seeds 5-9, where
`evosynth` and `evosynth__cost` already ran (v3-confirm) and DE and PSO alone are now run
(plan v3-confirm-iso, results_v3/confirm).

- Unit: per task, the seed mean over seeds 5-9. Tests: two-sided Wilcoxon signed-rank over the 12 tasks.
- **Primary (compute):** log of total compute per run, `evosynth__cost` vs `de`. Confirmed if p < 0.05
  and the geometric-mean ratio is < 1.
- **Primary (accuracy):** selected test score, `evosynth__cost` vs `de`. "Same accuracy" is claimed only
  if this test is not significant AND the mean difference is within ±0.2 points (the real-data tie
  margin). If EvoSynth is significantly worse, the claim becomes a compute-accuracy trade-off and the
  paper says so with the numbers.
- The two primary tests are reported without correction; the claim needs both.
- Secondary (reported, not decisive): the same two tests for `evosynth` (default) vs `de`, and for both
  variants vs `pso`; ERT to the easy and hard targets (targets on seeds 5-9 have no Random Search run,
  so they are the median method's score); Holm over the secondary tests.
- Whatever the outcome, the paper reports the seeds 0-4 and 5-9 results side by side.

**Outcome (run 2026-12-01, 120 runs):** both primary conditions met. Compute ratio 0.726 (lower on
10/12 tasks, p = 0.034); score −0.057 points (W/T/L 3/1/8, p = 0.110). Secondary: default vs DE 0.86×
(p = 0.27), +0.27 points; cost vs PSO 1.30× (p = 0.11), +0.46 points; default vs PSO 1.54× (p = 0.034).
Tables: `results_v3/confirm/summary/bench_compute.md`, handbook 08b Table A4.
