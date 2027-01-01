# MetaC-Net

Cross-study metacognitive analysis of the [Confidence Database](https://osf.io/s46pr/) — a public archive of 180 independent behavioral studies spanning perception, memory, motor, and reasoning tasks.

Does metacognitive performance- the relationship between confidence and accuracy - learned
in one cognitive domain (e.g. visual perception) transfer to another (e.g. memory)? This
project builds an end-to-end pipeline on the public **Confidence Database** (Rahnev et al.,
2020, *Nature Human Behaviour*) to find out, and reports what it actually found, including
the negative results and the bugs it hit along the way.


## What this does

1. **Inventory & audit** all 180 study files: column detection, encoding issues, duplicate rows, domain classification from readme text.
2. **Harmonize** studies with a trustworthy accuracy signal into one standardized per-trial table (91/180 studies, ~2.1M trials).
3. **Compute metacognitive measures**: type-1 accuracy, confidence-accuracy correlation, type-2 AUROC, and full meta-d'/M-ratio (Maniscalco & Lau, 2012) where eligible.
4. **Train and evaluate MetaC-Net**, a model that predicts trial-level correctness from confidence, under a leave-one-domain-out protocol (with leakage audit, ablation, explainability, and bootstrap uncertainty).
5. **MetaC-Net v2**: extends the baseline MLP with a GRU over each subject's trial history and a learned subject embedding, and shows measurable cross-domain transfer gains over the v1 baseline.

## Key finding

A model using only a trial's own confidence shows no cross-domain transfer beyond a simple baseline. A model that also uses recent trial history and subject identity (MetaC-Net v2) shows a consistent cross-domain advantage (+0.03 to +0.06 AUC) on every held-out domain — suggesting that what generalizes across cognitive domains is how a person's confidence-accuracy relationship evolves over time, not a single trial's confidence in isolation.

## Contents

- `MetaC_Net.ipynb` — the full analysis pipeline, runnable top to bottom against the Confidence Database archive.

## Data

This notebook expects the Confidence Database's `data_*.csv` / `readme_*.txt` files in a local directory (see `DATA_DIR` at the top of the relevant cells). The archive itself is not included here and should be obtained from its [OSF repository](https://osf.io/s46pr/).
\
## Repo contents

| File | Content |
|---|---|
| `MetaC_Net.ipynb` | The full executed pipeline, notebook form, 0 errors on re-run |
| `MetaC_Net_PROJECT_REPORT.md` / `.pdf` | Full project report: methods, bugs found, results, limitations |
| `MetaC_Net_PROGRESS_REPORT.md` | Section-by-section build log (what's done, what's a stated simplification) |
| `study_inventory.csv` | 180-study metadata/audit table, with locked domain classification |
| `section7b_metad_results.csv` | Real meta-d′/M-ratio fits (62/91 studies) |
| `metacnet_v2_results.csv` | Leave-one-domain-out results, MetaC-Net v2 (GRU + subject embeddings) |
| `sec16_ablation.csv` | Study-identity-vs-domain ablation |


## Pipeline (what each stage does)

1. **Inventory & audit** - parse all 180 studies; detect confidence/accuracy/trial-order
   columns; count duplicates and parsing failures; reconcile README-vs-observed participant
   counts.
2. **Domain classification** - full-text keyword search with task-section confidence
   tagging; every initially-unclassified study individually resolved by reading its actual
   readme; locked into a three-way grouping (perception / memory / other) for the
   leave-one-domain-out design.
3. **Harmonization** - one standardized per-trial table across studies with a verified
   accuracy signal.
4. **Metacognitive measurement** — type-2 AUROC (all trustworthy studies) and real
   meta-d′/M-ratio via SDT maximum-likelihood fitting (where stimulus/response coding could
   be verified).
5. **ML baselines & MetaC-Net** - confidence-only logistic regression baselines, a
   lightweight MLP, and a GRU with trial-sequence + subject-embedding structure, all
   evaluated leave-one-domain-out.
6. **Leakage audit, ablation, explainability, uncertainty** - grouped train/test splits,
   study-identity ablation, coefficient inspection, bootstrap CIs.

## Reproducing

Open `MetaC_Net.ipynb` and run top to bottom against a local copy of the Confidence Database
archive extracted to the path referenced in the first cells. Each major stage is a
self-contained script (also included separately for direct reuse: harmonization, meta-d′
fitting, the ML pipeline, and the GRU model).


