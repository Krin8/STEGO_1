# Round 36 — matched head test on the position-weighted whole-frame pipeline

## Result

**The trained head did not meet the declared “helps” criterion.** On the 103 AMOS development evaluation cases, the selected HD head gained only **0.30 IoU points** on the equal-weight liver/spleen mean versus frozen H0. Its paired 99% CI is **−1.63 to +2.11**, liver IoU fell by **0.17** points, and the criterion required at least **+10 points**, a CI lower bound above zero, and no decline in either organ.

HD raised mean spleen IoU by **0.77** points, but its liver mean fell slightly and both organ-level paired CIs include zero. This is close to the frozen readout, not evidence that the trained head improves it.

## Scope and sealed protocol

- Development-only comparison: 25 calibration cases and 103 evaluation cases in the Round 34/35 five-fold split. The Round 33 TEST cohort and MRI were not opened in Round 36.
- Primary metrics below are per-case pooled IoU/Dice over **all native slices**. Configuration selection and snapshot trajectories use the 25 calibration cases and **every-third slices**.
- Both arms produce one hard three-class map (background, liver, spleen) from whole-frame clustering. U2 guided rendering and the exclusive many-to-one M-D mapping are used; no threshold or 3D cleanup is applied.
- **H0:** frozen B12 tokens with the Round 35 body-normalized position coordinates.
- **HD:** residual head `S = normalize(T + R(K))` with a trainable linear classifier, distilled from the sealed Round 34 soft teacher assignments. Training uses images and teacher assignments only; no labels enter the loss.
- M-D cluster-to-organ mapping and arm configuration selection use development labels. Thus, head training is label-free, but the semantic evaluation pipeline is **label-assisted**, not fully unsupervised end-to-end.
- HP / Round 27 P1 was excluded under Amendment 2 because its training set overlaps Round 36 calibration/evaluation cases outside its held-out fold. Fold lists, checkpoint hashes and overlap counts are in `HP_EXCLUSION_PROVENANCE.json`.

## Calibration-selected configurations

| Arm / snapshot | K | Position λ | Calibration liver IoU | Calibration spleen IoU | Equal-organ mean | Edge flags |
|---|---:|---:|---:|---:|---:|---|
| H0 / 0 | 96 | 0.50 | 69.830 | 59.400 | 64.615 | none |
| HD / 300 | 128 | 0.70 | 70.567 | 61.771 | 66.169 | K and λ at upper grid edge |

The selected HD result is **not bracketed**: the best K and λ are both at their largest tested values. No grid was extended. H0 uses the Round 35 matched configuration. Each arm shares one K across both organs and all folds; the separately selected H0 and HD configurations therefore use different K values.

### Snapshot trajectory (calibration scope only)

| Readout | K | λ | Liver IoU | Spleen IoU | Equal-organ mean IoU |
|---|---:|---:|---:|---:|---:|
| H0 / shared batch 0 | 96 | 0.50 | 69.830 | 59.400 | 64.615 |
| HD / 100 | 128 | 0.70 | 68.618 | 59.274 | 63.946 |
| HD / 300 | 128 | 0.70 | 70.567 | 61.771 | 66.169 |
| HD / 500 | 128 | 0.70 | 67.213 | 60.669 | 63.941 |

Batch 300 was selected. The calibration readout declines by 2.23 points from batch 300 to batch 500. Batch-zero HD is the same zero-residual initialization as H0. Full candidate results are in `CALIBRATION_TRAJECTORIES.csv`.

## Held-out development results — all native slices

Values are patient-mean per-case pooled metric ± sample SD, in percent; `n=103`.

| Arm | Liver IoU | Liver Dice | Spleen IoU | Spleen Dice | Equal-organ mean IoU |
|---|---:|---:|---:|---:|---:|
| H0, frozen | 72.145 ± 7.883 | 83.552 ± 5.914 | 60.148 ± 11.618 | 74.390 ± 10.197 | 66.147 |
| HD, selected batch 300 | 71.976 ± 6.859 | 83.510 ± 4.948 | 60.916 ± 15.498 | 74.330 ± 14.694 | 66.446 |

### Paired patient bootstrap: HD minus H0

10,000 resamples, seed `20261112`; intervals are 99% CIs in IoU/Dice points.

| Metric | HD − H0 | 99% CI |
|---|---:|---:|
| Liver IoU | −0.169 | [−1.872, 1.592] |
| Spleen IoU | +0.768 | [−2.167, 3.546] |
| Liver Dice | −0.042 | [−1.281, 1.272] |
| Spleen Dice | −0.060 | [−2.863, 2.534] |
| Equal-organ mean IoU | +0.299 | [−1.630, 2.113] |

Per case, HD improved liver IoU for 53/103 and spleen IoU for 72/103; the equal-organ mean improved in 60/103. The paired intervals do not establish a positive gain.

### Fold results

All values are case-mean percentages; the arm’s chosen K/λ is shared across folds.

| Fold | n | H0 liver IoU / Dice | HD liver IoU / Dice | H0 spleen IoU / Dice | HD spleen IoU / Dice |
|---:|---:|---:|---:|---:|---:|
| 0 | 21 | 73.21 / 84.30 | 71.41 / 82.93 | 61.34 / 75.61 | 65.21 / 78.49 |
| 1 | 21 | 71.76 / 83.36 | 74.05 / 84.99 | 61.53 / 75.46 | 65.69 / 78.82 |
| 2 | 20 | 69.55 / 81.53 | 71.85 / 83.40 | 57.13 / 72.06 | 64.33 / 78.02 |
| 3 | 20 | 71.52 / 83.09 | 72.87 / 84.25 | 65.45 / 78.83 | 68.63 / 80.98 |
| 4 | 21 | 74.53 / 85.36 | 69.74 / 82.00 | 55.39 / 70.08 | 41.25 / 55.83 |

Fold 4 is a notable spleen failure for HD; its spleen IoU is 14.14 points below H0 in that fold.

## Failure and empty-slice summaries

### Worst cases and cases below 40 IoU

- **H0 liver worst five:** amos_0083 39.06, amos_0225 41.82, amos_0349 48.55, amos_0238 51.02, amos_0141 53.35. Below 40: amos_0083 (1 case).
- **HD liver worst five:** amos_0349 41.20, amos_0083 53.65, amos_0111 56.03, amos_0204 57.06, amos_0016 58.57. Below 40: none.
- **H0 spleen worst five:** amos_0167 14.72, amos_0132 25.37, amos_0064 29.87, amos_0281 34.28, amos_0075 36.29. Below 40: amos_0064, amos_0075, amos_0132, amos_0167, amos_0281, amos_0284, amos_0342 (7 cases).
- **HD spleen worst five:** amos_0167 1.70, amos_0064 8.64, amos_0059 20.29, amos_0078 27.93, amos_0284 28.80. Below 40: amos_0014, amos_0016, amos_0059, amos_0064, amos_0078, amos_0094, amos_0111, amos_0121, amos_0127, amos_0167, amos_0284, amos_0332 (12 cases).

### False positives on empty-label slices

Counts aggregate all native slices in the 103 evaluation cases.

| Arm | Organ | Empty-label slices | Such slices with FP | FP pixels on empty-label slices |
|---|---|---:|---:|---:|
| H0 | Liver | 10,933 | 291 | 762,252 |
| HD | Liver | 10,933 | 673 | 2,617,183 |
| H0 | Spleen | 13,073 | 337 | 184,813 |
| HD | Spleen | 13,073 | 498 | 368,904 |

### Spleen cluster fragmentation diagnostic

This is the number of clusters containing more than 5% of a case’s GT spleen pixels, not a connected-component count.

| Arm | Cases by count of spleen-bearing clusters |
|---|---|
| H0 | 1: 4; 2: 47; 3: 33; 4: 14; 5: 4; 6: 1 |
| HD | 1: 7; 2: 57; 3: 31; 4: 6; 5: 2 |

## Training, initialization and provenance

The head was trained on the outer-training images only, for 500 updates in each of five folds (2,500 total); labels opened by training: 0. It used soft-target cross-entropy against the sealed 96-way Round 34 assignments, Adam with learning rate `0.0005`, zero weight decay, batch size 16, and fold seeds `20261111`, `20262111`, `20263111`, `20264111`, `20265111`. The encoder remained frozen. The 20-batch CPU timing probe averaged 2.242 seconds per batch and projected 1.557 hours for 2,500 updates.

MPS was unavailable on the execution host (macOS version below the required version), so the approved CPU fallback was used: 12 PyTorch threads, CPU assignment, Python 3.14.0, PyTorch 2.10.0, NumPy 2.4.4. Initialization gate: 40 slices, residual exactly zero, maximum `|S−T|=5.96e−7` (within `1e−6`), and zero hard-assignment mismatches.

| Fold | Seed | Fit cases | Mean loss, last 100 updates at 100 / 300 / 500 | Batch-300 checkpoint SHA-256 (prefix) |
|---:|---:|---:|---|---|
| 0 | 20261111 | 102 | 3.916 / 2.862 / 2.392 | `bb651478958c` |
| 1 | 20262111 | 102 | 3.899 / 2.846 / 2.390 | `29136e67bf82` |
| 2 | 20263111 | 103 | 3.911 / 2.858 / 2.402 | `122c5ef39291` |
| 3 | 20264111 | 103 | 3.899 / 2.858 / 2.396 | `a13d6efa7aa2` |
| 4 | 20265111 | 102 | 3.905 / 2.843 / 2.396 | `9efaeb4d688e` |

Full hashes for all 15 snapshots and their case/fold provenance are in `TRAINING_SEAL.json` and `MANIFEST.json`. Checkpoint hashes were recorded as produced.

## Label-use ledger and execution record

- Training label opens: **0**. Stage A prediction label opens: **0**.
- Calibration: 26 actual member opens across 25 unique cases; `amos_0021` was opened twice during recovery of a calibration cache. These labels were used for the declared calibration selection.
- Evaluation: all 103 held-out DEV labels opened once each after configuration sealing, for the declared outer-fold M-D mapping and scoring.
- TEST label opens: **0**. MRI label opens: **0**.
- `LABEL_ACCESS.jsonl` and `MEMBER_OPENS.jsonl` list the actual members and purposes. The sealed evaluation maps cover 103 cases and were hash-verified before scoring.
- Stage B had two report-only code errors after its label-derived per-case summaries were written: an undefined selected-config variable, then a mismatch between the shared batch-zero row’s `H0` label and the trajectory report’s expected `HD` label. Both were corrected; scoring resumed from hash-verified per-case summaries without reopening labels or changing predictions. Details and code hash are in `STAGEB_CODE_FIX.md` and `MANIFEST.json`.
- Scratch space never crossed the 15 GiB stop floor: minimum recorded was 18.46 GiB; final recorded free space was 24.84 GiB. Recorded end-to-end elapsed time was approximately 16.53 hours under the amended 18-hour cap.

## Decision rules

| Rule | Outcome |
|---|---|
| Absolute “helps” rule: equal-organ mean gain ≥10 IoU points, paired 99% CI lower bound >0, and neither organ falls | **Not met**: +0.299 points; CI lower bound −1.630; liver −0.169 |
| Relative 10% reading | **Not met**: +0.453% relative change |
| Any positive equal-organ point gain | Numerically +0.299, but CI includes zero; not established as a reliable gain |
| Organ-specific direction | Spleen +0.768; liver −0.169; both paired 99% CIs include zero |

## Checklist status from the completed evidence

- One hard multi-class output: **yes**, the evaluated clustering pipeline emits one exclusive background/liver/spleen map. The mapping from clusters to semantic classes is fitted with DEV labels, so the complete semantic method is not strictly unsupervised.
- Same K for both organs and all folds: **yes within each arm** (H0 K=96; HD K=128). H0 and HD use different selected K values.
- Whole-frame clustering for both organs: **yes in Round 36**. The earlier Round 33 TEST result used an ROI fit for spleen and is not the same pipeline.
- STEGO/head improvement ≥10 over frozen features: **no**. Round 36 tested the declared distillation residual head, not an eligible Round 27 P1 arm; P1 was excluded for fold leakage.
- Strong spleen with liver retained: the Round 33 ROI-spleen pipeline previously scored 66.746% spleen / 63.447% liver IoU on its one-time 80-case TEST. Round 36’s whole-frame head-off/HD development comparison is 60.148/72.145 and 60.916/71.976 respectively. The newer head adds no supported improvement, and its spleen result has a substantial low-performing tail. Round 33 TEST is spent; Round 36 does not validate a new pipeline on TEST.

## UNVERIFIED / limitations

1. There is one trained model per outer fold and no independent repeat of the five-fold experiment; this is not a multi-seed estimate of head-training variability.
2. HD’s selected K=128 and λ=0.7 are at the upper grid edges, so the optimum is not bracketed.
3. The 25 calibration cases and 103 evaluation cases are AMOS development data used in earlier exploratory rounds. The result is development-grade, not an untouched external validation.
4. The old Round 27 P1 checkpoints are excluded; this round cannot establish whether a fold-pure P1-trained head would help.
5. The image access log records 104 image reads across 103 cases, with `amos_0006` read twice. An initial failed image-only attempt read `amos_0006` before logging; the prediction seal is intact, but the image-read event count is incomplete. No label was opened in that attempt.
6. The result does not establish performance on any unobserved cohort. The Round 33 TEST result belongs to the earlier ROI-spleen pipeline only.

## Hashes

- `DECLARED.md`: `0572f5f3616dbd00d74edf0ac7d6064df7b5801226f11197dd107bd882e7dd2b`
- Amendments 1–4: `d44b090af3c92f6d067ca1cd5a26282f42ade4498b169b93fb2e022fbddf9661`; `f85cde68b22d027291cbe88015b582c77761f15f8874cfaee5508c3d38fc773a`; `33b2f97105aad0707f655ddc824a992cb85685fc5e1fac492a44b429f588f8bd`; `d34c49a004c2557d92098d805def1e509f2c3d15341748385eba6b6890f3050f`
- Evaluation map seal: `2da85dbd43c91f3bad8f0fb84313da0f3c829282d0e240c7734537e08bc7886c`
- Manifest: `52ae9c413cdb9ffd42b586a5afa3a8ca0c4169eec03acf738699477072a15334`

`MANIFEST.json` binds the declarations, source references, result files, label ledgers, code, nested seals, all 103 prediction records, all calibration-cache records and all 15 checkpoint hashes. `REPORT.sha256` separately binds this report to avoid a circular manifest hash.
