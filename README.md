# Causal Neural Networks for Estimating the Effects of Gut Microbes on Colorectal Cancer

ELEC/COMP 576 final project (Rossie Luo, Rice University).

One notebook that benchmarks ten causal effect estimators (naive, adjusted logistic regression, IPW, DML, and
TARNet / Dragonnet with plug-in, AIPW and TMLE) on semi-synthetic microbiome data, then applies the best one to
estimate the effect of carrying a bacterial species on colorectal cancer (CRC) in 1,395 stool metagenomes from 11
public cohorts.

## Files

| File | Contents |
|---|---|
| `causal_microbiome_crc_executed_hybrid.ipynb` | Full pipeline, with executed outputs |
| `data/` | Input CSVs (not included; see below) |
| `results/` | Created by the notebook: benchmark runs, effect tables, figures |

## Data

Data come from [`curatedMetagenomicData`](https://waldronlab.io/curatedMetagenomicData/) and are exported once in R.
The export script is in the first cell of the notebook. It writes:

- `data/crc_abundance.csv`, `data/crc_metadata.csv`: CRC and control stool samples (required)
- `data/stool_abundance_all.csv`, `data/stool_metadata_all.csv`: all adult stool samples, used only to pretrain the
  autoencoder (optional)

If the required CSVs are missing, the notebook runs in demo mode on a small synthetic dataset so every cell
executes. Demo-mode results are meaningless.

## Requirements

Python 3 with:

```
pip install numpy pandas scikit-learn scipy matplotlib joblib torch
```

Optional: `econml` for the causal forest baseline.

## Running

Open the notebook and run all cells. Settings are in the configuration cell at the top:

| Setting | Meaning |
|---|---|
| `N_JOBS` | Parallel workers (default 50; capped at the number of cores) |
| `NET_CROSSFIT`, `NET_SIZE`, `NET_TUNE` | Neural configuration; each combination saves to its own `results/` subfolder |
| `N_REPS`, `N_BOOT` | Benchmark replications per setting (30) and bootstrap resamples (200) |
| `POSITIVE_CONTROLS`, `NEGATIVE_CONTROLS` | Species to analyze; negative controls are suggested from the data if left empty |
| `REUSE_BENCHMARK` | Skip the benchmark if saved results exist |
| `RUN_NMF`, `RUN_AUTOENCODER`, `RUN_CAUSAL_FOREST` | Toggle the extended experiments |

The full run fits several thousand models and was run on an 80-core CPU server; no GPU is needed. Reduce `N_REPS`,
`N_BOOT` and `N_JOBS` for a quick run on a laptop.

## Notebook sections

1. Load and preprocess: 10% prevalence filter, CLR transform, host covariates
2. Sanity checks: cohort summary, leave-one-study-out CRC classifier
3. Estimators: classical estimators and the TARNet / Dragonnet PyTorch module
4. Semi-synthetic benchmark: linear and nonlinear confounding at three strengths
5. Real-data analysis: overlap trimming, bootstrap intervals, leave-one-cohort-out checks, E-values
6. Extended experiments: NMF community treatments, denoising-autoencoder covariates, causal forest

## Main results

- **Benchmark:** cross-fitted TARNet with TMLE had the lowest mean absolute error (0.047) and 99% interval coverage.
  It beat DML in five of six settings; DML was clearly better under strong nonlinear confounding.
- **Real data:** the crude 46-48 point gap in CRC rate for *F. nucleatum*, *P. micra* and *P. stomatis* falls to 5-14
  points after adjusting for host covariates and the rest of the microbiome. Two negative-control species show no
  effect.

These are adjusted associations from cross-sectional data, not established causal effects. See the report for
limitations.
