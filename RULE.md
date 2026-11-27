# Hackathon Rules

## 1. Scope and authority

The three challenge PDFs linked in [README.md](README.md) define the technical requirements. This file consolidates their shared rules; challenge-specific instructions and rubrics remain applicable. Administrative details marked pending require organizer approval before publication.

## 2. Scientific integrity

- Use the prescribed datasets, splits, cohorts, identifiers, constraints and core experiments. Optional extensions must be reported separately.
- Fit learned preprocessing and feature selection only on training data. Use validation for model selection and freeze code, models, thresholds and configurations before final testing. Public availability of source data does not authorize test-driven tuning.
- Use seeds 11, 23 and 37 for the prescribed stochastic experiments. Report every run, mean and standard deviation; do not select the best test run.
- Report failures, exclusions, limitations and negative results transparently. Do not remove difficult evaluation examples to improve scores.
- Disclose reused code, manual interventions, patches, external tools and AI assistance; credit individual team contributions and respect source licenses.
- Fabricated results, test-driven tuning and presenting uncredited work as one's own invalidate submissions. Reproduction failures or technical blockers affect relevant rubric scores but do not by themselves establish misconduct.
- Paid services and quantum hardware are not required. Hardware access, more qubits and positive performance differences earn no automatic bonus.

## 3. Challenge-specific requirements

### Challenge 1

Use only the official BorealTC subset for scored experiments (not Vulpi). Respect recording-level splits and planning-time feature availability; actual target traversal current is a label source, not an advance feature. Use the organizer-defined nonnegative cost proxy, graph and mission constraints. Demonstrate the trained predictor and Qiskit optimizer working together on at least one official mission. The quantum output must influence route choice. Report all missions, including invalid/missing routes and repair before/after results. Keep classical and quantum comparisons matched. Do not claim directly measured battery savings without supporting measurements and conversion.

### Challenge 2

Use the fixed N/V cohort, MLII channel and 216-sample windows `[r-72, r+144)` with the prescribed record split and SHA-256 selection. Core quotas: 128 training beats per class, 256 validation and 512 test beats overall, or available eligible examples if short. Use at most six qubits. Compare majority and RBF-SVM baselines on the prescribed cohort (same reduced features for SVM). Freeze one model for portability, attempt all five target frameworks and execute QInterpreter-generated application circuits in Qiskit and at least one additional framework. A manually rewritten circuit cannot substitute for translation. Use fixed audit beats and prescribed equivalence tolerances. Document blockers honestly; do not invent bugs. This is offline beat classification, not general diagnosis or real-time detection.

### Challenge 3

Use the common validated patient/lesion manifest and image-only core task. Keep patient and lesion groups disjoint; augmentation is training-only. Use the frozen ResNet-18 512-feature backbone, PCA(4), alternative four-feature representation, four-qubit trained circuit and six-class head. Include configurations A–E and all prescribed test metrics. Use up to 48 hash-selected training lesions per class and all their images; use all eligible validation/test lesions. Exclude corrupt files only under a documented common quality rule before testing. Report failed predictions and the prescribed bootstrap and shot probes. Do not claim clinical validation or unsupported population-wide fairness.

## 4. Required deliverables

Submit an English PDF covering all twelve sections of the challenge brief, supporting executable evidence, and a ten-minute team video. Each member must appear and contribute identifiably. Only the first 10:00 is assessed. Show the actual application in a live or recorded demonstration. Include an accessible video link in both PDF and README; judges must not need to request playback permission.

## 5. Schedule, submission and licensing

- Opening: Friday, November 27, 2026, at 12:00 PM.
- Final upload deadline: **Monday, November 30, 2026, at 8:00 AM**.
- All times are Chicago time (CST, UTC−06:00; America/Chicago).
- Each team must create its own folder in the [official Google Drive folder](https://drive.google.com/drive/folders/1lKSxDEDGu_dLeXBy8AREUl415ubpZPMr?usp=drive_link) and upload the complete project by the deadline. GitHub links may supplement, but do not replace, the uploaded deliverables.
- Original repository and team-submitted code must use the [MIT License](LICENSE). Retain third-party licenses and attribution; MIT does not override dataset or dependency terms.
- Do not access, copy, modify or delete other teams’ submissions without authorization.

Registration, team size, multiple-challenge participation, late-submission exceptions and remaining administrative details are subject to organizer confirmation.

Organizers must release the prescribed common resources before training and communicate any corrections consistently and with version identifiers. Required challenge data and tools must be accessible without payment or account-gated dataset access.

## 6. Conduct and evaluation

Follow the [code of conduct](CODE_OF_CONDUCT.md). Scores follow the challenge-specific [rubrics](EVALUATION.md), not a raw performance leaderboard.
