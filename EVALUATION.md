# Evaluation Criteria — Qiskit Fall Fest 2026

Each challenge is scored out of 100: document and supporting evidence 85; video 15. The following tables preserve the respective challenge PDF rubrics. Each semicolon-separated subcriterion is worth five points unless the entire criterion is worth five points.

## Submission channel and deadline

Evaluation is based on the project uploaded to the team folder in the [official Google Drive](https://drive.google.com/drive/folders/1lKSxDEDGu_dLeXBy8AREUl415ubpZPMr?usp=drive_link) by **Monday, November 30, 2026, at 8:00 AM**, Chicago time (CST, UTC−06:00; America/Chicago). The technical rubrics and point allocations below are unchanged.

## Challenge 1 — Rover Energy Challenge

| Criterion | Subcriteria | Points |
|---|---|---:|
| Accessible explanation | Problem/concepts; data/assumptions; connected pipeline explanation | 15 |
| Machine learning | Preparation/splits; model/training; baseline; metrics/error analysis | 20 |
| Quantum optimization | Formulation; encoding; Qiskit implementation; decoding/feasibility; controlled classical comparison | 25 |
| Integrated results | Complete mission/cost reporting; repeated runs and interpretation | 10 |
| Reproducibility | Environment/configuration; executable evidence and reproduction instructions | 10 |
| Scientific discussion | Supported conclusions, limitations and appropriate attribution | 5 |
| Video | Clarity; demonstration consistent with PDF; participation and use of ten minutes | 15 |
| **Total** | | **100** |

Required metrics: MAE and RMSE with counts and condition-specific errors; valid missions/total and constraint violations; reference cost, distance and duration for every returned route; training/planning times and quantum resources. Compare distance-based classical reference, exact classical control and quantum planner with identical trained predictions for the latter two. Savings = 100 × (reference cost − proposed cost) / reference cost on matched valid missions with positive reference cost. Evaluator score R = 100/M × sum(r_i), where r_i = optimal reference cost / returned route reference cost for valid routes, zero for invalid/missing routes; M includes all official missions. Report all seeds 11, 23, 37.

Tie-break: document score, then reproducibility, then quantum optimization; recognize remaining ties.

## Challenge 2 — QInterpreter for ECG

| Criterion | Subcriteria | Points |
|---|---|---:|
| Accessible explanation | Problem/ECG labels; beginner-friendly explanation connecting all stages | 10 |
| Data integrity | Fixed cohort and labels; preprocessing and leakage prevention | 10 |
| QML application | Qiskit circuit/model; training/frozen inference; classical comparison and prediction metrics | 15 |
| QInterpreter evaluation | Actual translations/matrix; minimal issue evidence; cause analysis; patches or justified workarounds with checks; supported improvements/limitations | 25 |
| Equivalence and controls | Shared frozen inputs/parameters; ordering/semantic checks; numerical or sampling-aware comparison; application-score/label comparison | 20 |
| Reproducibility | Versions, artifacts, commands and verifiable execution evidence | 5 |
| Video | Clear explanation; actual demonstration consistent with PDF; participation and use of ten minutes | 15 |
| **Total** | | **100** |

Required metrics: confusion matrix, per-class precision/recall/F1, macro-F1, balanced accuracy, V recall and average precision for V if continuous scores are available; accuracy supplementary. Compare majority and RBF-SVM baselines. Audit first 10 N and 10 V test beats in prescribed hash order (all available if fewer). Exact comparisons: TVD = 0.5 × sum of absolute probability differences, tolerance 1e-6; scalar observables/kernel entries absolute difference ≤ 1e-6. For finite shots use 4,096 shots and seeds 11, 23, 37 with sampling-aware uncertainty, not exact tolerance. Report score/label agreement, raw differences, timings and resources. Attempt all five frameworks; distinguish generated, executed, equivalent, mismatch and blocked. Blockers earn supported analysis credit, not execution/equivalence credit. No minimum bug count.

Tie-break: document score, QInterpreter evaluation, equivalence, reproducibility; recognize remaining ties.

## Challenge 3 — Quantum-Classical Skin Lesion Classification

| Criterion | Subcriteria | Points |
|---|---|---:|
| Accessible explanation | Problem/labels; beginner-friendly explanation connecting image processing, classical learning and quantum learning | 10 |
| Data integrity | Source/splits/manifests; preparation and leakage prevention; class imbalance and evaluation units | 15 |
| Classical features | Backbone/checkpoint/frozen extraction; justified compression/optimization with valid fitting and search | 10 |
| Quantum hybrid model | Encoding/circuit/readout; functional integration and training; gradients/stopping/parameters; worked example and execution evidence | 20 |
| Controlled evaluation | Classical controls; matched feature/quantum ablations; complete metrics and uncertainty; finite-shot/resource/error analysis | 20 |
| Reproducibility | Versions, artifacts, manifests, commands and verifiable outputs | 5 |
| Scientific discussion | Supported conclusions, limitations, interpretation of rare classes and appropriate attribution | 5 |
| Video | Clarity; demonstration consistent with document; participation and use of ten minutes | 15 |
| **Total** | | **100** |

Core configurations: A, 512-feature linear classifier; B, PCA(4) linear; C, PCA(4) compact MLP; D, PCA(4) four-qubit hybrid; E, alternative four-feature method with identical hybrid head. All use the same frozen ResNet-18 backbone and matched protocol. Average image probabilities per lesion before argmax in class order ACK, BCC, MEL, NEV, SCC, SEK. Primary metric lesion macro-F1; report balanced accuracy, per-class precision/recall/F1/support, confusion matrix, accuracy, MEL recall/support, macro OvR ROC-AUC and per-class average precision when continuous scores are available. Report image-level metrics separately, undefined metrics explicitly, all three seeds, learning curves and resources. Compute a 95% CI for the selected hybrid versus matched classical macro-F1 difference with 1,000 paired patient bootstrap resamples (seed 2026). Compare noiseless and 1,024-shot inference on first 24 test images by ascending img_id with seeds 11, 23, 37, without retraining.

Tie-break: document score, controlled evaluation, data integrity, reproducibility; recognize remaining ties.

## Common scoring scale

| Fraction of subcriterion points | Interpretation |
|---:|---|
| 0% | Absent, incorrect or unsupported/contradicted by evidence |
| 25% | Mentioned with little development or support |
| 50% | Partially developed with substantial gaps |
| 75% | Correct and supported with minor omissions |
| 100% | Complete, clear, correct and verifiable |

Two judges score independently; average their totals. If the difference is greater than 15 points, obtain a third independent score and use the median of the three totals. Apply the challenge-specific tie-break sequence. The video is assessed only within its first ten minutes. Negative results can receive full credit when supported; raw accuracy, savings, more bugs, circuit size and hardware access confer no automatic bonus.
