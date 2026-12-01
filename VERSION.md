# EvoSynth-Bench: Version History & Changelog

### Version 3.0.0 (Release Date: 2026-12-02)
- **The v3 study** (`results/v3/`), run with EvoSynth after its to-do list (shared-population mode,
  cost-aware and rank-normalised rewards, selection strategies, Nevergrad baselines):
  - **Benchmark:** 12 YAHPO Gym `rbv2` surrogate tasks × 5 seeds × 18 methods, 500 evaluations,
    noise σ = 0.36 points calibrated on the real datasets (`calibration/`); 1,080 runs.
  - **Ablations:** 20 one-factor changes of EvoSynth and 2 of Random Search, seeds 0–2; 828 runs.
  - **Confirmation:** the most promising ablation and the compute claim re-tested on fresh seeds
    5–9 under decision rules fixed before running (`DECISION_RULES.md`); 360 runs.
  - **Real data:** Covertype, Adult, Poker Hand and HIGGS on the v2 splits, including a
    one-thread rerun for a fair wall-clock comparison; 30 runs.
  - Summary tables, statistical tests, critical-difference diagrams, anytime curves and per-task
    compute tables for each study; `REPORT.md` with the findings, including a correction of a
    compute claim made in its first version.
- Every run has `manifest.json`, `result.json`, its per-evaluation trajectory, controller events and
  log. Refitted final models (`model.pkl`, 3.2 GB) are not included. Local machine paths were
  replaced by `.`.
- `pilot/` (before the checkpoint fixes) and `superseded/` (Poker Hand runs before the LightGBM
  `min_child_weight` fix) are kept, each with a note.
- Split definitions, catalogue, loader and `results/smoke_seed42/` are unchanged from 2.1.0.

### Version 2.1.0 (Release Date: 2026-11-27)
- **First results on the v2 splits** (`results/smoke_seed42/`), seed 42, Covertype and Adult:
  EvoSynth, Random Search, Optuna TPE, FLAML and untuned models scored once on the held-out
  test rows; the CVGS-500 optimizer ablation (GA, PSO, DE, CMA-ES alone vs EvoSynth);
  a parallel-evaluation speed-up benchmark; neural architecture search on Fashion-MNIST.
- **Trajectories:** every evaluation of the EvoSynth searches, the ablation, the NAS run and
  the Optuna studies, with the decoded configurations.
- **Run records:** `result.json` and `manifest.json` for all 13 runs (scores, selected
  configurations, confirmation step, inference cost, settings, package versions).
- Split definitions, catalogue and loader are unchanged from 2.0.0.

### Version 2.0.0 (Release Date: 2026-11-26)
- **Real-world datasets replace the synthetic benchmark.** Eight datasets with their exact
  evaluation splits (`data_seed = 42`): Covertype, HIGGS (OpenML 98k), Adult, Airlines,
  Poker Hand (v2), MiniBooNE, Jannis, and Fashion-MNIST for neural architecture search.
- **Split definitions** (`data/splits/`): held-out test rows split off first, then the search and
  retraining rows from the rest, so test rows are never seen by any search.
- **Catalogue** (`data/datasets.csv`): source, OpenML id, source licence, size, metric, split sizes.
- **New `scripts/load_dataset.py`**: downloads each dataset from its original source, applies
  EvoSynth's preprocessing and the splits; validates the split files.
- **Removed:** the synthetic pathological classification benchmark and the v1 optimization
  trajectories (recorded on that benchmark with an earlier engine). Both remain available in
  version 1.0.0 on Zenodo.
- **Fixed:** the DOI in the README and metadata now points to this record (10.5281/zenodo.23645119).

### Version 1.0.0 (Release Date: 2026-10-25)
- Initial release: a 2,000-instance synthetic pathological classification benchmark (30% label
  noise) and 120 multi-algorithm HPO trajectory records (GA, PSO, DE, CMA-ES), with
  `scripts/load_dataset.py`.
