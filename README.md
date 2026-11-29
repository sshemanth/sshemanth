# Sri Sai Hemanth Bollepalli

**Medical imaging and trustworthy machine learning.** Master of Artificial Intelligence, University of Technology Sydney.

I build segmentation and detection models for clinical imaging, then try to break them. External validation across hospitals, attribution maps, occlusion and counterfactual tests: the question I keep asking is whether a model learned the pathology or a shortcut that happens to correlate with it. One paper at MICCAI 2026. Open to PhD positions.

[Portfolio](https://sshemanth.github.io/my-portfolio/) · [ORCID](https://orcid.org/0009-0009-8684-6763) · [Email](mailto:sshemanthofficial@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sshemanth/)

---

## Selected work

| Project | What it does | Result |
|---|---|---|
| **[BraTS-METS 2026](https://github.com/sshemanth/brats2026)**<br/>Resection cavity segmentation | Region-aware Residual Encoder nnU-Net v2 with an asymmetric Tversky–BCE loss, five-fold ensembling and region-consistency post-processing | Resection cavity Dice **0.46 → 0.58**, instance F1 **0.24 → 0.59**, HD95 down **36%**, on the official BraTS 2026 validation platform. [MICCAI 2026 paper](https://papers.miccai.org/miccai-2026-sat/BraTS_METS_008.html) |
| **[brats-mets-primus-rc](https://github.com/sshemanth/brats-mets-primus-rc)**<br/>Cavity-focused sampling | Primus V3-S transformer with cavity-weighted patch sampling, ensembled with the CNN in probability space | Resection cavity Dice **0.18 → 0.50** on fold 0, lesion F1 **0.80**. Bootstrap CI on the ensemble gain: 0.005–0.065 |
| **[knee-mri-weak-supervision](https://github.com/sshemanth/knee-mri-weak-supervision)**<br/>Labels without expert annotation | Three report labellers (regex, MedGemma-4B, local Qwen 27B) score free-text radiology reports in six languages; scores are averaged into soft labels for a 2.5D ConvNeXt with per-finding attention | **0.880** macro AUC on the RSNA 2026 hidden test set, **0.863** on 58 expert-labelled studies |
| **[af-ecg-xai](https://github.com/sshemanth/af-ecg-xai)**<br/>Does the model read the atrium? | 12-lead ECG AF detection trained on PTB-XL, tested without retraining on Chapman-Shaoxing and Georgia. Six attribution methods plus occlusion and counterfactual edits, benchmarked against a model that sees **only RR intervals** | Asks whether AF detectors use atrial features or just irregular beat timing. Regular-response and paced AF are analysed as the subgroups where the shortcut fails |
| **[trust-admet](https://github.com/sshemanth/trust-admet)**<br/>Trust-aware molecular property prediction | Six model families with calibration, applicability domain, conformal prediction and uncertainty modules, served as a CLI, FastAPI service and Gradio app | External AUROC above **0.91** (Random Forest) after removing 1,325 train-overlap molecules. [Archived on Zenodo](https://doi.org/10.5281/zenodo.20997792) |
| **[multimodal-lesion-diagnosis](https://github.com/sshemanth/multimodal-lesion-diagnosis)**<br/>Rare-class-aware skin lesion diagnosis | Dual-image and metadata fusion for MILK10k, rare-class oversampling, masked-label loss, out-of-fold ensemble weight search | **0.515** official challenge score. Higher local OOF scores did not survive domain shift, which is written up as the main finding |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/repo-map-dark.svg" />
  <img src="assets/repo-map-light.svg" width="100%" alt="brats2026, the challenge model, feeds brats-mets-primus-rc, which reuses its trainer and loss. That repository hands its patient-grouped splits to the lesion-level guarantees work, which is in progress." />
</picture>

---

## How I work

- **Report the number that survived, not the one that flattered.** Local out-of-fold scores that collapse on a hidden test set are written up as the finding, not quietly dropped.
- **External data is never used for training or tuning.** Where a model is tested on another hospital's data, the thresholds and seeds are locked before the test set is touched, and each evaluation is fingerprinted with a SHA-256 hash of the model files.
- **Leakage gets checked, not assumed.** Patient-grouped splits, longitudinal checks, and train-overlap removal are part of the pipeline rather than a footnote.
- **Negative results stay in.** The ECG work exists because a high AUROC does not tell you the model looked at the right thing.

---

## Parts you can reuse

These come from repositories with an open licence.

- An nnU-Net v2 trainer with the region-aware Tversky and BCE loss: [`nnUNetTrainerCoreCavityV3ResEncL.py`](https://github.com/sshemanth/brats-mets-primus-rc/blob/main/nnunet_trainers/nnUNetTrainerCoreCavityV3ResEncL.py)
- A Primus V3-S trainer that samples resection cavity patches more often: [`nnUNetTrainerPrimusV3S_RegionAwareRC.py`](https://github.com/sshemanth/brats-mets-primus-rc/blob/main/nnunet_trainers/nnUNetTrainerPrimusV3S_RegionAwareRC.py)
- Five-fold BraTS-METS 2026 splits grouped by patient, so no patient is in both training and validation: [`splits_final_grouped.json`](https://github.com/sshemanth/brats-mets-primus-rc/blob/main/results/fold0/splits_final_grouped.json)
- A rule-based labeller for knee MRI reports in six languages, with a negation check: [`regex_labeler.py`](https://github.com/sshemanth/knee-mri-weak-supervision/blob/main/labelling/regex_labeler.py)
- Applicability domain, conformal prediction and uncertainty modules for molecular models: [`trust_admet/trust`](https://github.com/sshemanth/trust-admet/tree/main/src/trust_admet/trust)

---

## Other repositories

| Repository | What it is |
|---|---|
| [ciphersuite](https://github.com/sshemanth/ciphersuite) | DealX, a commitment CRM with a tamper-evident promise ledger, Ed25519-signed Merkle checkpoints and an offline proof verifier. Node 22, TypeScript, React 19, SQLite |
| [tallyx](https://github.com/sshemanth/tallyx) | Clean-room double-entry accounting and GST engine in TypeScript. Exact money, immutable journal, gap-free voucher numbering |
| [my-portfolio](https://github.com/sshemanth/my-portfolio) | The portfolio site, Next.js 16 static export with a Three.js neural network behind the page |
| [abalone-age-classification](https://github.com/sshemanth/abalone-age-classification) | Comparison of FNN, neuro-fuzzy (SONFIN), gradient boosting and stacking for abalone age class. Stacking reaches 0.808 |
| [metal-surface-defect-detection](https://github.com/sshemanth/metal-surface-defect-detection) | YOLOv8 industrial surface inspection on the NEU defect dataset, with a Streamlit operator dashboard and PDF quality reports |
| [chat-analyzer](https://github.com/sshemanth/chat-analyzer) | Message statistics, activity timelines and sentiment trends from exported chat logs |

---

## Stack

Python · PyTorch · nnU-Net v2 · MONAI · timm · scikit-learn · RDKit · TypeScript · React · Docker · Weights & Biases

---

Questions about the code, or a bug: open an issue in the repository. Anything else: [sshemanthofficial@gmail.com](mailto:sshemanthofficial@gmail.com) or [LinkedIn](https://www.linkedin.com/in/sshemanth/).
