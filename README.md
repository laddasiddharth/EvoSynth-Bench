# EvoSynth-Bench: Benchmark Splits and Results for AutoML Meta-Optimizers

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23645119.svg)](https://doi.org/10.5281/zenodo.23645119)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Dataset Version](https://img.shields.io/badge/Version-v3.0.0-emerald.svg)](VERSION.md)

**EvoSynth-Bench** is the benchmark definition and the run records used to evaluate **EvoSynth**,
which selects online among evolutionary optimizers (GA, PSO, DE and CMA-ES, with a UCB1 bandit)
while it tunes hyperparameters.

**Version 3.0** adds the full v3 study ([`results/v3/`](results/v3/), summarised
[below](#results-v300-the-v3-study)): 12 YAHPO Gym surrogate tasks × 5 seeds × 18 methods,
the ablations, a pre-registered replication on fresh seeds and the real-data case study, with
every run's settings, final result and trajectory.

Version 2 defines **eight real-world datasets** (seven tabular classification datasets and
Fashion-MNIST for neural architecture search) and the **exact rows** every method is searched,
retrained and tested on. Anyone can therefore reproduce the experiments on identical data and
compare a new optimizer on the same footing.

> Version 1.0.0 (synthetic "pathological" dataset and early optimization trajectories) has been
> retired and remains available in the Zenodo version history. See [VERSION.md](VERSION.md).

Version 2.1 adds the **first results on these splits** ([`results/smoke_seed42/`](results/smoke_seed42/)):
every evaluation of EvoSynth, Optuna TPE and the optimizer ablation, plus the final
held-out scores of every method.

---

## Datasets

| Dataset | Source | Rows | Features | Classes | Metric | Test / search / train rows |
| :--- | :--- | ---: | ---: | ---: | :--- | :--- |
| Covertype | [UCI](https://archive.ics.uci.edu/dataset/31/covertype) (scikit-learn `fetch_covtype`) | 581,012 | 54 | 7 | accuracy | 20,000 / 20,000 / 60,000 |
| HIGGS (98k version) | [OpenML 23512](https://www.openml.org/d/23512) | 98,050 | 28 | 2 | ROC AUC | 20,000 / 20,000 / 60,000 |
| Adult (Census Income) | [OpenML 1590](https://www.openml.org/d/1590) | 48,842 | 14 | 2 | ROC AUC | 12,000 / 20,000 / 36,000 |
| Airlines delay | [OpenML 1169](https://www.openml.org/d/1169) | 539,383 | 7 | 2 | ROC AUC | 20,000 / 20,000 / 60,000 |
| Poker Hand (v2) | [OpenML 1569](https://www.openml.org/d/1569) | 1,025,000 | 10 | 9 | accuracy | 20,000 / 20,000 / 60,000 |
| MiniBooNE | [OpenML 41150](https://www.openml.org/d/41150) | 130,064 | 50 | 2 | ROC AUC | 20,000 / 20,000 / 60,000 |
| Jannis | [OpenML 41168](https://www.openml.org/d/41168) | 83,733 | 54 | 4 | accuracy | 20,000 / 20,000 / 60,000 |
| Fashion-MNIST | [torchvision](https://github.com/zalandoresearch/fashion-mnist) | 70,000 images | 28×28 | 10 | accuracy | official 10,000 test / 10,000 search-train / 2,500 search-validation |

Binary datasets are scored with ROC AUC (several are imbalanced, e.g. Adult 76/24);
multiclass datasets with accuracy. The full catalogue, with source licences, is
[`data/datasets.csv`](data/datasets.csv).

**The data itself is not redistributed.** Each dataset is downloaded from its original source
under that source's licence (listed in `data/datasets.csv`); this release contributes the split
definitions, preprocessing and loader.

## How the splits are made

For each tabular dataset (all with `data_seed = 42`):

1. **test**: a stratified sample of *test rows*, split off first. No search ever sees these rows.
2. **search**: a stratified sample from the remaining rows; optimizers cross-validate candidate
   configurations on it.
3. **train**: a stratified sample from the remaining rows; the selected configuration (and every
   baseline) is retrained on it and scored once on **test**.

`search` and `train` may overlap (both are training data); neither overlaps `test`.
Fashion-MNIST keeps its official test set and draws the search-train and search-validation
images from the official training set.

Row indices refer to the row order of the source as downloaded (scikit-learn / OpenML /
torchvision), counting from 0.

## Preprocessing

Applied once to the whole dataset, identically for every method (no labels are used):

- labels re-coded to `0..K-1` (sorted original labels);
- categorical / text columns → integer codes (categories sorted), missing → their own code;
- missing numeric values → the column median (HIGGS has 1 such row).

## Results (v3.0.0): the v3 study

The full write-up is [`results/v3/REPORT.md`](results/v3/REPORT.md); the decision rules fixed before
the replication runs are in [`results/v3/DECISION_RULES.md`](results/v3/DECISION_RULES.md).

| Study | Set-up | Runs | Folder |
| :--- | :--- | ---: | :--- |
| Benchmark | 12 YAHPO Gym `rbv2` surrogate tasks (6 `super`, 39 dimensions; 3 `xgboost`, 15; 3 `ranger`, 9), seeds 0–4, 500 evaluations, noise σ = 0.36 points; 18 methods | 1,080 | `bench/` |
| Ablations | 20 one-factor changes of EvoSynth and 2 of Random Search, seeds 0–2, each paired with its default | 828 | `ablation/` |
| Confirmation | The one promising ablation and the compute claim, re-tested on fresh seeds 5–9 under rules fixed in advance | 360 | `confirm/` |
| Real data | Covertype, Adult, Poker Hand, HIGGS on the v2 splits; seed 42; 10,000 search rows; 500 evaluations; same refit on the train rows (Covertype and Adult baselines other than NGOpt: the v2.1 runs in `results/smoke_seed42/`) | 30 | `search/`, `baselines/` |
| Noise calibration | 20 configurations × 5 splits per real dataset, giving the benchmark noise σ | | `calibration/` |

The 18 methods: EvoSynth (default islands, shared population, rank-normalised reward, cost-aware
reward); GA, PSO, DE and CMA-ES alone; Nevergrad NGOpt, DE, PSO and CMA (typed and array
parametrization); Optuna TPE; Random Search.

**Main findings** (benchmark score = noise-free test score of the selected configuration; compute =
the surrogate's training time summed over evaluations; per-task statistics, Wilcoxon over the 12 tasks):

| Measure | Result |
| :--- | :--- |
| Accuracy | EvoSynth is level with the best single optimizers (DE, PSO) and significantly better than Optuna TPE, Random Search, GA alone and NGOpt (Holm p 0.017–0.038) |
| Total compute | Cost-aware EvoSynth uses 0.77× DE's compute at the same score (lower on 11/12 tasks, p = 0.002); replicated on seeds 5–9: 0.73× (10/12, p = 0.034), score −0.06 points (p = 0.11). No consistent difference against PSO alone |
| Compute and evaluations to target | No significant difference |
| Wall-clock time (real data, one evaluation thread each) | No win: EvoSynth 7,502 s in total against Optuna 6,754, NGOpt 7,540 and Random Search 8,494 |
| Real data, held-out test | Within 0.12 points of the best other tuner on every dataset |

> **Correction inside the study.** A first version of the report (1 December 2026) claimed
> 2.5–4× less compute to a target than DE, from medians pooled over all tasks. Per task, with the
> expected running time (ERT) of the COCO platform, that does not hold; the report states both.

**Layout.** `<study>/<task or dataset>/<method>/seed_<k>/` holds `manifest.json` (command, full
settings, package versions, timing), `result.json` (selected configuration, scores, cost),
`trajectory.csv` or `population.csv` (every evaluation), `events.jsonl` (controller decisions) and
`run.log`. Each study has a `summary/` folder: tables (`bench_table.md`, `bench_compute.md`,
`bench_per_task.md`, `bench_tests.md`, `main_table.md`, `bench_ablation.md`), the critical-difference
diagram and anytime curves. `comparison/` compares v3 with the v2 runs; `pilot/` and `superseded/`
are kept with notes on why they were replaced. The refitted final models (`model.pkl`, 3.2 GB) are
not included; each run can be repeated from its manifest.

**Reproducing.** In the [EvoSynth repository](https://github.com/paarthureddy/EvoSynth),
`python tools/run_experiments.py <plan>` with the plans `v3-main`, `v3-ablation`, `v3-confirm`,
`v3-confirm-iso`, `v3-real-before` and `v3-real-after`, then `evosynth summary --results-dir results_v3`. The
surrogates need YAHPO Gym 1.0.2 and its `rbv2` data. Local paths in the records were replaced by `.`.

## Results (v2.1.0): smoke run, seed 42

EvoSynth, Random Search and Optuna TPE each had 500 evaluations on 10,000 of the search rows
(2-fold CV), the same confirm-before-select step (top 5 distinct configurations re-scored with
5-fold CV) and the same refit on the train rows. FLAML had the same wall time as EvoSynth.
Every method is scored once on the test rows.

| Method | Covertype test accuracy | Adult test ROC AUC |
| :--- | ---: | ---: |
| Untuned XGBoost / LightGBM / RandomForest / ExtraTrees | 85.58 / 84.69 / 89.09 / 89.77 | 92.70 / 92.92 / 90.74 / 89.15 |
| FLAML | 92.53 | **93.13** |
| Random Search | **93.89** | 92.98 |
| Optuna TPE | 93.87 | 92.95 |
| EvoSynth | **93.89** | 92.96 |

Also included: an optimizer ablation on Covertype (GA, PSO, DE and CMA-ES each alone for 500
evaluations vs EvoSynth; best search CV 82.21 / 82.35 / 82.34 / 82.35 vs 82.35), a speed-up
benchmark (6.1× from parallel evaluation on 12 threads) and neural architecture search on
Fashion-MNIST (81.8% validation accuracy, 160 evaluations). One seed only: differences of a few
hundredths between tuned methods are ties.

| Folder | Contents |
| :--- | :--- |
| `summary/` | `main_table.csv` (test score, latency, model size per method), `ablation_table.csv`, `nas_table.csv`, `convergence/` (best-so-far curves) |
| `trajectories/` | One row per evaluation: `evosynth_<dataset>.csv` (phase, island, fitness, configuration), `optuna_tpe_<dataset>.csv`, `ablation_cvgs500_covertype_{evosynth,isolated}.csv`, `nas_fashion_mnist_evosynth.csv` |
| `runs/` | `<run>.result.json` (scores, selected configuration, confirmation, inference cost) and `<run>.manifest.json` (command, settings, package versions, timing) for all 13 runs |

Fitness values are 2-fold CV scores in percent on the 10,000 search rows (accuracy for
Covertype, ROC AUC for Adult). Random Search's per-trial scores were not recorded; its final
result is in `runs/`. The runs were produced by the EvoSynth command
`python tools/run_experiments.py smoke`.

---

## Repository organization

```text
EvoSynth-Bench/
├── data/
│   ├── datasets.csv            # catalogue: source, OpenML id, licence, size, metric, split sizes
│   └── splits/
│       ├── <dataset>.csv       # row_index, split (test | search | train | search+train)
│       └── fashion_mnist.csv   # row_index, split (search_train | search_val)
├── results/
│   ├── smoke_seed42/           # v2.1.0: summary tables, per-evaluation trajectories, run records
│   └── v3/                     # v3.0.0: benchmark, ablations, confirmation, real data, REPORT.md
├── scripts/
│   └── load_dataset.py         # downloads a dataset, applies the preprocessing and the splits
├── metadata.json               # schema.org metadata
├── VERSION.md                  # version history
├── requirements.txt
├── LICENSE                     # CC BY 4.0 (this release's files)
└── README.md
```

## Quickstart

```bash
git clone https://github.com/laddasiddharth/EvoSynth-Bench.git
cd EvoSynth-Bench
pip install -r requirements.txt
python scripts/load_dataset.py                 # validate the split files (no download)
python scripts/load_dataset.py --fetch adult   # download Adult and build its splits
```

```python
import sys; sys.path.insert(0, "scripts")
from load_dataset import load_splits

parts = load_splits("higgs")            # downloads once (OpenML cache), then splits
X_search, y_search = parts["search"]    # tune on these rows
X_train,  y_train  = parts["train"]     # retrain the chosen configuration
X_test,   y_test   = parts["test"]      # score once
```

The same splits are produced inside EvoSynth by `evosynth.datasets.partition` (exported with
`tools/export_splits.py` in the EvoSynth repository).

---

## License

The files in this release (split definitions, catalogue, results, scripts, documentation) are licensed
under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. The datasets remain under
their own licences; see `data/datasets.csv` and each source page.

## Citation

```bibtex
@dataset{evosynth_bench_2026,
  author    = {Loya, Kaushal and Ladda, Siddharth and Reddy, Paarthu and Narang, Priyansh and Kharat, Shivam},
  title     = {EvoSynth-Bench: Benchmark Splits and Results for AutoML Meta-Optimizers},
  year      = {2026},
  publisher = {Zenodo},
  version   = {v3.0.0},
  doi       = {10.5281/zenodo.23645119},
  url       = {https://doi.org/10.5281/zenodo.23645119}
}
```
