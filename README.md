<img src="assets/header.svg" width="100%" alt="Sri Sai Hemanth Bollepalli — medical AI and trustworthy machine learning. Master of AI, UTS Sydney. MICCAI 2026 BraTS-METS accepted. Open to PhD positions." />

<img src="assets/highlights.svg" width="100%" alt="0.715 TC lesion-wise Dice on BraTS-METS 2026 hidden test; 2.7x resection cavity Dice gain; 0.912 external AUROC on B3DB; 0.88 macro AUC on knee MRI across 12 findings." />

A model that scores 0.95 on a held-out split has told you almost nothing. It may have learned the pathology. It may have learned the scanner, the hospital, the referral pattern, or the fact that sicker patients get imaged on a different machine.

Most of my work is that second question: **did it learn the thing, or a shortcut that correlates with the thing?** External validation on other hospitals' data, attribution maps tested for faithfulness, occlusion and counterfactual edits, and a baseline simple enough to beat. When the honest answer is "the shortcut wins," that becomes the finding.

<img src="assets/pipeline.svg" width="100%" alt="Pipeline: data from brain and knee MRI, molecular graphs and radiology reports; prepare with resampling, patient-grouped splits and leakage checks; model with CNNs, transformers, GNNs and LLMs; validate with k-fold, five seeds, hidden and external tests, ablations and error analysis; then a trust layer of calibration, conformal prediction, uncertainty and applicability domain." />

## Selected work

| Project | Result |
|:--|:--|
| **[BraTS-METS 2026](https://github.com/sshemanth/brats2026)**<br/><sub>Resection cavity segmentation</sub> | Region-aware Residual Encoder nnU-Net v2, asymmetric Tversky–BCE loss, five-fold ensembling. Cavity Dice **0.46 → 0.58** · instance F1 **0.24 → 0.59** · HD95 **−36%** on the official validation platform. [Paper (MICCAI 2026)](https://papers.miccai.org/miccai-2026-sat/BraTS_METS_008.html) |
| **[brats-mets-primus-rc](https://github.com/sshemanth/brats-mets-primus-rc)**<br/><sub>Cavity-focused sampling</sub> | Primus V3-S transformer with cavity-weighted patch sampling, ensembled with the CNN. Cavity Dice **0.18 → 0.50** · lesion F1 **0.80** · bootstrap CI on the gain 0.005–0.065 |
| **[knee-mri-weak-supervision](https://github.com/sshemanth/knee-mri-weak-supervision)**<br/><sub>Labels without expert annotation</sub> | Three report labellers score free-text radiology reports in six languages, fused into soft labels for a 2.5D ConvNeXt. **0.880** macro AUC on the hidden test set · **0.863** on 58 expert-labelled studies |
| **[af-ecg-xai](https://github.com/sshemanth/af-ecg-xai)**<br/><sub>Does the model read the atrium?</sub> | AF detection trained on PTB-XL, tested without retuning on Chapman-Shaoxing and Georgia. Six attribution methods, occlusion and counterfactual edits, against a model that sees **only RR intervals** |
| **[trust-admet](https://github.com/sshemanth/trust-admet)**<br/><sub>Trust-aware molecular prediction</sub> | Six model families with calibration, applicability domain, conformal prediction and uncertainty. External AUROC **> 0.91** after removing 1,325 train-overlap molecules. [Zenodo](https://doi.org/10.5281/zenodo.20997792) |
| **[multimodal-lesion-diagnosis](https://github.com/sshemanth/multimodal-lesion-diagnosis)**<br/><sub>Rare-class skin lesion diagnosis</sub> | Dual-image and metadata fusion for MILK10k with rare-class oversampling and masked-label loss. **0.515** official score — higher local OOF scores did not survive domain shift, which is the written finding |

## Under the hood

**Weak supervision — 12 knee findings with no expert image labels**<br/>Reports in six languages, three independent labellers, soft-label fusion. The 58 expert-labelled studies are never trained on; they pick the epoch.

<img src="assets/knee-pipeline.svg" width="100%" alt="Knee MRI pipeline: radiology reports through regex, MedGemma-4B and Qwen 27B labellers, fused into soft labels, supervising a 2.5D ConvNeXt that outputs 12 scores. 0.880 macro AUC." />

**Trust profiles — every prediction ships with more than a score**<br/>Calibration, applicability domain, uncertainty and explainability are model outputs, not a discussion section.

<img src="assets/trust-framework.svg" width="100%" alt="TRUST-ADMET framework: molecules through fingerprints, graphs and SMILES tokens into six model families, then a trust layer of calibration, applicability domain, uncertainty and explainability, delivered as CLI, REST API, Gradio, Docker and a Zenodo DOI." />

**Resection cavities — where a segmentation model quietly fails**<br/>Small, low-contrast, often absent. Region-aware loss plus cavity-weighted sampling, measured lesion-by-lesion rather than by voxel average.

<img src="assets/primus-rc.svg" width="100%" alt="Resection cavity Dice by method: standard nnU-Net 0.184 versus Primus with RC-focused sampling 0.495. Whole tumour, tumour core and enhancing tumour shown alongside for context." />

## How I work

- **Report the number that survived, not the one that flattered.** Local out-of-fold scores that collapse on a hidden test set are written up as the finding, not quietly dropped.
- **External data is never used for training or tuning.** Thresholds and seeds are locked before the test set is touched, and each evaluation is fingerprinted with a SHA-256 hash of the model files.
- **Leakage gets checked, not assumed.** Patient-grouped splits, longitudinal checks and train-overlap removal are part of the pipeline, not a footnote.
- **Negative results stay in.** The ECG work exists because a high AUROC does not tell you the model looked at the right thing.

## Timeline

<img src="assets/timeline.svg" width="100%" alt="Timeline as a git log: now — lesion-level conformal guarantees and AF detection from 12-lead ECG; 2026 — Master of AI at UTS, Primus RC work, BraTS-METS paper accepted, TRUST-ADMET on Zenodo, knee MRI; 2025 — start Master of AI; 2024 — B.Tech, JNTU Kakinada." />

<img src="assets/github-stats.svg" width="100%" alt="GitHub activity over the last 12 months: contributions, commits, public repositories and active days, with a weekly contribution chart and language breakdown." />

## Reuse

From repositories with an open licence.

| What | Where |
|---|---|
| nnU-Net v2 trainer with the region-aware Tversky + BCE loss | [`nnUNetTrainerCoreCavityV3ResEncL.py`](https://github.com/sshemanth/brats-mets-primus-rc/blob/main/nnunet_trainers/nnUNetTrainerCoreCavityV3ResEncL.py) |
| Primus V3-S trainer that oversamples cavity patches | [`nnUNetTrainerPrimusV3S_RegionAwareRC.py`](https://github.com/sshemanth/brats-mets-primus-rc/blob/main/nnunet_trainers/nnUNetTrainerPrimusV3S_RegionAwareRC.py) |
| Five-fold BraTS-METS splits grouped by patient | [`splits_final_grouped.json`](https://github.com/sshemanth/brats-mets-primus-rc/blob/main/results/fold0/splits_final_grouped.json) |
| Knee report labeller, six languages, negation handling | [`regex_labeler.py`](https://github.com/sshemanth/knee-mri-weak-supervision/blob/main/labelling/regex_labeler.py) |
| Applicability domain, conformal and uncertainty modules | [`trust_admet/trust`](https://github.com/sshemanth/trust-admet/tree/main/src/trust_admet/trust) |

## Elsewhere

[ciphersuite](https://github.com/sshemanth/ciphersuite) — commitment CRM with a tamper-evident promise ledger and an offline proof verifier ·
[tallyx](https://github.com/sshemanth/tallyx) — clean-room double-entry accounting and GST engine ·
[my-portfolio](https://github.com/sshemanth/my-portfolio) — the site ·
[abalone-age-classification](https://github.com/sshemanth/abalone-age-classification) — neuro-fuzzy vs boosting vs stacking ·
[metal-surface-defect-detection](https://github.com/sshemanth/metal-surface-defect-detection) — YOLOv8 industrial inspection ·
[chat-analyzer](https://github.com/sshemanth/chat-analyzer) — chat statistics and sentiment

---

<sub>Python · PyTorch · nnU-Net v2 · MONAI · timm · scikit-learn · RDKit · TypeScript · React · Docker · Weights & Biases</sub>

<sub>[Portfolio](https://sshemanth.github.io/my-portfolio/) · [ORCID](https://orcid.org/0009-0009-8684-6763) · [sshemanthofficial@gmail.com](mailto:sshemanthofficial@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sshemanth/)</sub>
