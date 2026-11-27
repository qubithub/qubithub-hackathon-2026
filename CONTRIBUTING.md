# Participation and Submission Guidelines

## 1. Official Google Drive submission workflow

The hackathon opens Friday, November 27, 2026, at 12:00 PM. All project files must be uploaded by **Monday, November 30, 2026, at 8:00 AM**, Chicago time (CST, UTC−06:00; America/Chicago).

1. Open the [official Google Drive submission folder](https://drive.google.com/drive/folders/1lKSxDEDGu_dLeXBy8AREUl415ubpZPMr?usp=drive_link).
2. Create one folder for your team. Recommended name: `Challenge-01_Team-Name` (replace the number and name as appropriate).
3. Upload your complete project, including the English PDF, executable source code or notebooks, dependencies, configurations, results, supporting evidence, MIT license notice and team README. Include the accessible video URL in both the README and PDF.
4. Verify all uploads are complete and that organizers can access the files. Test video playback without your own signed-in session.
5. Finish uploading before the deadline. Do not edit another team's folder.

GitHub may be used for version control, but a fork, pull request or private GitHub repository is not required for submission. A repository link alone is not a substitute for the uploaded project. Preserve the frozen commit or equivalent version identifier and hashes for reproducibility.

## 2. Recommended team folder structure

```text
team-solution/
├── README.md
├── LICENSE                   # MIT for original code
├── requirements.txt          # or equivalent dependency lock(s)
├── report/solution.pdf
├── src/
├── notebooks/
├── configs/
├── manifests/
├── artifacts/
├── results/
└── evidence/
```

Adapt paths as necessary. Do not commit secrets, tokens, private keys, or unnecessarily large datasets. Provide authorized download instructions and hashes instead. Respect third-party licenses.

## 3. Team README and submission record

Include team name, challenge number, project title, member names and contributions, repository URL (if used), frozen commit or version/configuration hashes, final version identifier, software and hardware details, environment installation commands, data acquisition, training and evaluation commands, output locations, report path, video URL, known limitations and external code/AI attribution. Provide commands that work in a clean environment and explain any separate framework environments.

## 4. Required evidence by challenge

### Challenge 1

- Complete executable learning-to-planning pipeline and Qiskit circuits.
- Final model/configuration, official seeds, full logs and result tables.
- Organizer-template predictions and routes, with mission ID, method, seed, ordered node sequence and required prediction identifiers.
- Worked validation mission, constraint checks, invalid and repaired outputs.

### Challenge 2

- Native Qiskit model, common QInterpreter circuit, generated artifacts for attempted targets (or failure logs), adapters and patches.
- Per-environment dependency locks, QInterpreter commit, model/configuration hashes and frozen repository commit.
- Beat manifest (record ID, annotation index, label, split), preprocessing/model artifacts, core and audit predictions.
- Five-target compatibility matrix, exact errors, minimal reproducers, patch diffs, regression checks and raw numerical/sampling comparisons.

### Challenge 3

- Executable image processing, feature extraction, reduction, Qiskit training and inference.
- Patient/lesion and selected training-lesion manifests, class mapping, exclusions, source/checkpoint hashes.
- Fitted preprocessing, selectors, trained parameters, circuit specification and all model/run predictions.
- Image- and lesion-level results, evaluation script, learning curves, confidence interval procedure, finite-shot probe and resource measurements.
- Prediction rows: image ID, patient ID, lesion ID, true label, split, configuration, seed, six probabilities (ACK, BCC, MEL, NEV, SCC, SEK), predicted class and failure status when applicable.

## 5. Final checklist

- [ ] All twelve report sections and worked example follow the selected PDF.
- [ ] English PDF is understandable without opening the code.
- [ ] Required controls, seeds, metrics and failed cases are documented.
- [ ] Clean-environment execution instructions and artifacts are available.
- [ ] Frozen code/model/configuration and final submission version are identified.
- [ ] Data licenses, third-party code, AI assistance and member contributions are credited.
- [ ] Ten-minute video includes every member and actual application demonstration.
- [ ] Video link appears in both PDF and README and works without requesting permission.
- [ ] Evaluators can access the submission; no secrets are included.
- [ ] Complete project is uploaded to the team Google Drive folder by the deadline.
- [ ] MIT license notice is included for original code; third-party licenses are preserved.
