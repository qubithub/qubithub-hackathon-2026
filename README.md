# Qiskit Fall Fest 2026 — Hackathon

Welcome to the QubitHUB hackathon. Develop an integrated quantum computing solution, evaluate it against appropriate classical references, and communicate reproducible scientific evidence. Quantum advantage is not a prerequisite for success.

## Challenges

| Challenge | Mission | Complete specification |
|---|---|---|
| 01 — Rover Energy Challenge | Learn traversal costs and use Qiskit to optimize feasible rover routes. | [Challenge 1 PDF](challenges/Qiskit_Fall_Fest_2026_Challenge_1_Rover_Energy.pdf) |
| 02 — QInterpreter for ECG Arrhythmia Classification | Train a Qiskit classifier and test frozen-model portability through QInterpreter. | [Challenge 2 PDF](challenges/Qiskit_Fall_Fest_2026_Challenge_2_QInterpreter_ECG.pdf) |
| 03 — Quantum-Classical Skin Lesion Classification | Combine frozen ResNet-18 features, feature compression and trainable quantum learning. | [Challenge 3 PDF](challenges/Qiskit_Fall_Fest_2026_Challenge_3_Skin_Lesion_Classification.pdf) |

### Challenge 1 — Rover Energy

Use the [BorealTC dataset](https://github.com/norlab-ulaval/BorealTC) (`python` branch, `data/borealtc`, MIT license). Train a current-derived traversal-cost predictor and integrate it with a functioning Qiskit route optimizer. Compare a distance-based reference, exact classical optimization with the trained predictor, and quantum optimization with identical predictions and mission constraints. QML prediction is optional; quantum route selection is mandatory. Report MAE, RMSE, route feasibility, costs, resource use and all assigned missions. The source recordings are terrestrial robot measurements; constructed graphs and proxy costs are not measured Mars routes or battery savings.

### Challenge 2 — QInterpreter for ECG

Use [MIT-BIH Arrhythmia Database v1.0.0](https://physionet.org/content/mitdb/1.0.0/) (ODC Attribution v1.0) and [QInterpreter-Composer](https://github.com/qubithub/QInterpreter-Composer). Classify N and V beats using the prescribed subject-separated cohort and a Qiskit model of at most six qubits. Compare against majority-class and RBF-SVM baselines. Attempt Qiskit, Cirq, PennyLane, Amazon Braket and PyQuil; execute and compare the generated application circuit in Qiskit and at least one additional framework. Preserve compatibility evidence and distinguish numerical equivalence from classification performance. [Research article](https://peerj.com/articles/cs-2318/).

### Challenge 3 — Skin Lesion Classification

Use [PAD-UFES-20 v1](https://data.mendeley.com/datasets/zr7vgbcyr2/1) (CC BY 4.0; [authors' repository](https://github.com/labcin-ufes/PAD-UFES-20)). Predict ACK, BCC, MEL, NEV, SCC and SEK using clinical smartphone images. Extract 512 features with frozen pretrained ResNet-18, compare PCA(4) with an alternative four-feature method, and train a four-qubit Qiskit component with a six-class head. Evaluate all five prescribed classical/hybrid configurations on the common patient-separated manifest. Primary metric: lesion-level macro-F1. Include paired patient-bootstrap uncertainty and finite-shot sensitivity.

## Deliverables

| Artifact | Assessment |
|---|---:|
| English-language solution PDF and supporting executable evidence | 85 |
| Ten-minute team explanation video | 15 |
| Total | 100 |

Explain the entire solution for readers with basic programming knowledge and no prior domain or quantum computing expertise. Follow all twelve report sections in the selected challenge PDF. Include reproducible code, dependencies, frozen commit, configurations, predictions, results and attribution. Every team member must appear in the video; include its accessible URL in the report and team README.

## Participation workflow

1. Read the complete challenge specification and [rules](RULE.md).
2. Obtain the organizer-issued benchmark, manifests and templates before training.
3. Develop and validate the solution; freeze all choices before testing.
4. Prepare the report, video and evidence following [submission instructions](CONTRIBUTING.md).
5. Create your team folder in the [official Google Drive submission folder](https://drive.google.com/drive/folders/1lKSxDEDGu_dLeXBy8AREUl415ubpZPMr?usp=drive_link) and upload the complete project before the deadline.
6. Review the [evaluation rubric](EVALUATION.md) and [code of conduct](CODE_OF_CONDUCT.md).

## Schedule and release status

| Milestone | Date and time |
|---|---|
| Hackathon opening | Friday, November 27, 2026, at 12:00 PM |
| Final submission deadline | **Monday, November 30, 2026, at 8:00 AM** |

All times are Chicago time (CST, UTC−06:00; America/Chicago). The development and submission window is 68 hours.

**Official submission portal:** [Google Drive](https://drive.google.com/drive/folders/1lKSxDEDGu_dLeXBy8AREUl415ubpZPMr?usp=drive_link). Each team must create its own folder and upload its complete project there. A GitHub pull request is not required.

Registration conditions, team size and results announcement remain to be confirmed.

The challenge briefs require additional organizer releases: Challenge 1 benchmark and evaluator; Challenge 2 pinned QInterpreter environment and cohort-selection resources; Challenge 3 frozen patient/lesion manifest and feature-extraction settings. These assets are not supplied by this documentation package. Check official announcements before commencing scored experiments.

Free local simulation is sufficient; no paid quantum service is required. Medical challenges are educational benchmarks, not validated diagnostic systems.

## License

Original repository code and original team-submitted code are released under the [MIT License](LICENSE). Third-party datasets, code, pretrained weights and other materials retain their respective licenses and attribution requirements.

## Support

Use the organizer-designated communication channel for technical questions and versioned clarifications. GitHub Discussions is a proposed channel, subject to activation. Do not post private credentials, patient information or confidential submissions in public threads.
