# AMOS liver and spleen segmentation: results guide

This page is the short entry point for readers. The detailed reports preserve
what each experiment actually did and its full metrics.

## At a glance

| Experiment | Cohort / scope | Liver IoU | Spleen IoU | What it shows |
|---|---|---:|---:|---|
| [Round 33 primary](ROUND33_TEST.md) | 80-case one-time TEST, all native slices | 63.447% ± 8.462 | 66.746% ± 14.324 | Met the predeclared reference (liver ≥60, spleen ≥55) for the earlier pipeline. |
| [Round 36 frozen H0](ROUND36_DEVELOPMENT.md) | 103 AMOS development evaluation cases, all native slices | 72.145% ± 7.883 | 60.148% ± 11.618 | Frozen B12 features with whole-frame clustering for both organs. |
| [Round 36 trained HD](ROUND36_DEVELOPMENT.md) | Same 103 development cases | 71.976% ± 6.859 | 60.916% ± 15.498 | The distillation head gained only 0.30 points on the equal-organ mean; it did not meet the declared criterion. |

IoU/Dice values are percentages summarized as patient-mean ± sample SD.
Round 33 is the only result in this table from the one-time locked TEST run.
Round 36 is development-grade and does not validate a new system on TEST.

## What worked

- Round 33 produced one hard three-class map and crossed its declared test
  reference for both organs. The primary row was 63.447 liver / 66.746 spleen
  IoU. Its secondary 3D-cleanup row was 63.548 / 68.903.
- Round 36 tested a whole-frame K-means map for both liver and spleen, with one
  K per arm shared across organs and folds (H0 K=96; HD K=128).

## What did not work or remains unproven

- The Round 33 test success used whole-frame clustering for liver and an
  anatomical ROI for spleen. It does **not** establish whole-frame spleen
  performance.
- The Round 36 head gain was +0.299 equal-organ IoU points (99% paired CI
  −1.630 to +2.113), far below the required +10. Liver fell by 0.169 points;
  the declared head-improvement rule was not met.
- Round 36 used the declared teacher-distillation residual head. The older
  Round 27 P1 checkpoints were excluded because their training data overlapped
  cases outside their folds; this is not a clean P1-head comparison.
- K-means cluster formation and head training were label-free, but the semantic
  cluster-to-organ mapping and configuration selection used development labels.
  Therefore, the complete semantic pipeline is label-assisted, not fully
  unsupervised semantic segmentation.
- Round 36 had 12 of 103 evaluation cases below 40 spleen IoU, so its average
  does not mean every spleen was segmented well.

## How to read these reports

1. Read [Round 33](ROUND33_TEST.md) for the earlier externally tested pipeline.
2. Read [Round 36](ROUND36_DEVELOPMENT.md) for the matched frozen-vs-head
   comparison and its failure analysis.
3. Keep the scopes separate: Round 33's test scores and Round 36's development
   scores are not a same-cohort head comparison.

The GitHub copies contain reports only. Original audit manifests, detailed
member-open ledgers, per-case outputs, checkpoint files and prediction arrays
remain in the local `audit/` and scratch trees; the reports state the relevant
seal and manifest hashes. Verify the copied report files with `SHA256SUMS.txt`.
No images, ground-truth masks or generated prediction arrays are published here.
