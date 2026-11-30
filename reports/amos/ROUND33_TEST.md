# Round 33 · one-time locked TEST

80 AMOS CT cases, all native slices. Primary is the combined hard map without cleanup. IoU and Dice are per-case pooled percentages summarized by mean ± sample SD.

| Map | Organ | IoU % | Dice % | Empty GT slices | Empty slices with FP | FP voxels on empty slices |
|---|---|---:|---:|---:|---:|---:|
| primary | liver | 63.447 ± 8.462 | 77.297 ± 6.646 | 8840 | 83 | 120636 |
| primary | spleen | 66.746 ± 14.324 | 79.020 ± 12.344 | 10329 | 418 | 312558 |
| cleanup | liver | 63.548 ± 8.652 | 77.356 ± 6.814 | 8840 | 18 | 41907 |
| cleanup | spleen | 68.903 ± 14.448 | 80.559 ± 12.330 | 10329 | 55 | 80656 |
| A0 | liver | 63.356 ± 8.465 | 77.228 ± 6.663 | 8840 | 87 | 121970 |
| A0 | spleen | 35.719 ± 10.755 | 51.717 ± 11.827 | 10329 | 814 | 1386611 |

Joint generalization reference (liver ≥60%, spleen ≥55%): met.

| Paired contrast | Organ | Metric | Delta, points | 99% CI |
|---|---|---|---:|---|
| primary minus A0 | liver | iou | 0.091 | 0.024 to 0.208 |
| primary minus A0 | liver | dice | 0.069 | 0.018 to 0.154 |
| primary minus A0 | spleen | iou | 31.028 | 27.290 to 34.367 |
| primary minus A0 | spleen | dice | 27.303 | 23.885 to 30.533 |
| cleanup minus primary | liver | iou | 0.100 | -0.109 to 0.452 |
| cleanup minus primary | liver | dice | 0.059 | -0.114 to 0.309 |
| cleanup minus primary | spleen | iou | 2.157 | 1.236 to 3.304 |
| cleanup minus primary | spleen | dice | 1.539 | 0.843 to 2.413 |

Patient bootstrap used 10,000 draws and seed 20261112. Primary predictions had 137,156 contested voxels before arbitration. Mean spleen fragmentation was 2.263 clusters across 80 spleen-bearing cases. PER_CASE.csv gives every case, organ and row. FAILURES.csv lists all sub-40% cases and each worst five.

Liver primary worst five: amos_0208 (41.13%), amos_0156 (42.50%), amos_0193 (44.88%), amos_0301 (45.01%), amos_0166 (46.41%). Cases below 40%: 0.

Spleen primary worst five: amos_0088 (13.85%), amos_0330 (24.71%), amos_0156 (25.78%), amos_0034 (30.67%), amos_0176 (40.23%). Cases below 40%: 4.

## Provenance and access

Declaration SHA-256 b8b18968d05a83893ff0fde24ed75a5ebf36312e1cc70cb193d1844026ad322f. Global prediction manifest SHA-256 3718cb732821d1c2be53dc735c826e8365b985df82d3fbede11d7f89d5e932e0. All five DEV primary maps matched bitwise. Every TEST prediction passed the geometry and nonempty-organ gate before scoring. Actual member opens are listed in ACTUAL_OPENS.jsonl. TEST labels opened once each. MRI opens zero.

## UNVERIFIED

Generalization beyond the locked AMOS CT cohort, including MRI and other acquisition settings, remains unmeasured.

Runtime projection was 1–2 hours. Elapsed time through primary scoring was 53.7 minutes. Minimum recorded free scratch space was 26.04 GiB. The actual-member ledger records 165 opens across the replay, prediction and scoring phases. Historical audit coverage included 476 records and previously sealed resolutions for offline ancillary logs.

## Descriptive site/scanner breakdown

| Site | Scanner | Cases | Primary liver IoU % | Primary spleen IoU % |
|---|---|---:|---:|---:|
| center | Aquilion ONE | 41 | 61.79 | 67.33 |
| center | Brilliance16 | 1 | — | — |
| people | SOMATOM Force | 38 | 65.27 | 66.25 |
