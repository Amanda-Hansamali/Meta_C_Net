# MetaC-Net

Does metacognitive performance- the relationship between confidence and accuracy - learned
in one cognitive domain (e.g. visual perception) transfer to another (e.g. memory)? This
project builds an end-to-end pipeline on the public **Confidence Database** (Rahnev et al.,
2020, *Nature Human Behaviour*) to find out, and reports what it actually found, including
the negative results and the bugs it hit along the way.

**Status:** core pipeline is built, executed, and verified.
See [`MetaC_Net_PROJECT_REPORT.md`](MetaC_Net_PROJECT_REPORT.md) /
[`MetaC_Net_PROJECT_REPORT.pdf`](MetaC_Net_PROJECT_REPORT.pdf) for full details, and
[`MetaC_Net_PROGRESS_REPORT.md`](MetaC_Net_PROGRESS_REPORT.md) for the section-by-section
build log.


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


## Data

Raw input: `s46pr-osfstorage-Confidence_Database-archive.zip` (OSF Storage component of the
Confidence Database; not redistributed here — obtain from OSF directly). 180 paired
`data_*.csv` / `readme_*.txt` files.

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


