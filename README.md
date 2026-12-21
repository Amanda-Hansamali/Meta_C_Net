# MetaC-Net

Does metacognitive performance — the relationship between confidence and accuracy — learned
in one cognitive domain (e.g. visual perception) transfer to another (e.g. memory)? This
project builds an end-to-end pipeline on the public **Confidence Database** (Rahnev et al.,
2020, *Nature Human Behaviour*) to find out, and reports what it actually found, including
the negative results and the bugs it hit along the way.

**Status:** core pipeline (Sections 4-23 of the project spec) built, executed, and verified.
See [`MetaC_Net_PROJECT_REPORT.md`](MetaC_Net_PROJECT_REPORT.md) /
[`MetaC_Net_PROJECT_REPORT.pdf`](MetaC_Net_PROJECT_REPORT.pdf) for full details, and
[`MetaC_Net_PROGRESS_REPORT.md`](MetaC_Net_PROGRESS_REPORT.md) for the section-by-section
build log.

## Headline finding

A model using only a single trial's confidence value shows **no** evidence of cross-domain
transfer (leave-one-domain-out AUC gap ≈ 0). A model using recent trial history and subject
identity (a small GRU with learned subject embeddings) **does** show a consistent transfer
advantage (+0.03 to +0.06 AUC) over the same confidence-only baseline, on every held-out
domain. Both results are reported — the richer model doesn't erase the simpler one's null
finding, it adds context to it.

## Repo contents

| File | What it is |
|---|---|
| `MetaC_Net.ipynb` | The full executed pipeline, notebook form, 0 errors on re-run |
| `MetaC_Net_PROJECT_REPORT.md` / `.pdf` | Full project report: methods, bugs found, results, limitations |
| `MetaC_Net_PROGRESS_REPORT.md` | Section-by-section build log (what's done, what's a stated simplification) |
| `study_inventory.csv` | 180-study metadata/audit table, with locked domain classification |
| `harmonized_trials.csv.gz` | ~2.1M-trial standardized per-trial dataset (91/180 studies with verified accuracy) |
| `stim_resp_check.csv` | Per-study eligibility check for real meta-d′ fitting |
| `section7_metacog_by_study.csv` | Type-1 accuracy, confidence-accuracy r, type-2 AUROC per study |
| `section7b_metad_results.csv` | Real meta-d′/M-ratio fits (62/91 studies) |
| `sec9_baseline_in_domain.csv` | In-domain confidence-only logistic regression baselines |
| `sec11_14_lodo.csv` | Leave-one-domain-out results, MetaC-Net v1 (lightweight MLP) |
| `metacnet_v2_results.csv` | Leave-one-domain-out results, MetaC-Net v2 (GRU + subject embeddings) |
| `sec16_ablation.csv` | Study-identity-vs-domain ablation |
| `sec18_uncertainty.csv` | Bootstrap confidence intervals on leave-one-domain-out AUCs |
| `*.png` | Domain-distribution and variable-availability figures |

## Data

Raw input: `s46pr-osfstorage-Confidence_Database-archive.zip` (OSF Storage component of the
Confidence Database; not redistributed here — obtain from OSF directly). 180 paired
`data_*.csv` / `readme_*.txt` files.

## Pipeline (what each stage does)

1. **Inventory & audit** — parse all 180 studies; detect confidence/accuracy/trial-order
   columns; count duplicates and parsing failures; reconcile README-vs-observed participant
   counts.
2. **Domain classification** — full-text keyword search with task-section confidence
   tagging; every initially-unclassified study individually resolved by reading its actual
   readme; locked into a three-way grouping (perception / memory / other) for the
   leave-one-domain-out design.
3. **Harmonization** — one standardized per-trial table across studies with a verified
   accuracy signal.
4. **Metacognitive measurement** — type-2 AUROC (all trustworthy studies) and real
   meta-d′/M-ratio via SDT maximum-likelihood fitting (where stimulus/response coding could
   be verified).
5. **ML baselines & MetaC-Net** — confidence-only logistic regression baselines, a
   lightweight MLP, and a GRU with trial-sequence + subject-embedding structure, all
   evaluated leave-one-domain-out.
6. **Leakage audit, ablation, explainability, uncertainty** — grouped train/test splits,
   study-identity ablation, coefficient inspection, bootstrap CIs.

## Known bugs found and fixed (see the full report for details)

- Accuracy-column detection missed substring variants like `Accuracy_col` — fixed.
- Two studies (`Constant_2022`, plus the `Arbuzova_2021` pair) had **filename-mismatched
  readmes** — the data file and its real readme were named inconsistently in the archive.
  Found by checking for orphaned files on both sides, fixed via a verified manual override.
- The first accuracy-derivation heuristic (`Stimulus == Response`) was **wrong 44% of the
  time** on the studies that needed it — caught by sanity-checking the resulting accuracy
  rates, and dropped entirely rather than patched piecemeal.

## Known limitations (not hidden, see the full report)

- Harmonized dataset covers 91/180 studies; real meta-d′ covers 62/91 of those.
- Meta-d′ is fit pooled per study, not per-subject-then-averaged.
- MetaC-Net v2 uses capped sequence length (20 trials) and subsampled training data for
  tractable runtime.
- The "other" domain group pools motor + reasoning + (empty) value_decision; a study-identity
  ablation shows real heterogeneity within domains that this grouping doesn't capture.

## Reproducing

Open `MetaC_Net.ipynb` and run top to bottom against a local copy of the Confidence Database
archive extracted to the path referenced in the first cells. Each major stage is a
self-contained script (also included separately for direct reuse: harmonization, meta-d′
fitting, the ML pipeline, and the GRU model).


