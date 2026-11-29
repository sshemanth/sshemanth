# Sri Sai Hemanth Bollepalli

Master of Artificial Intelligence, University of Technology Sydney<br/>
Medical image analysis · validation under distribution shift · uncertainty quantification

[ORCID](https://orcid.org/0009-0009-8684-6763) · [Email](mailto:sshemanthofficial@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sshemanth/) · [Portfolio](https://sshemanth.github.io/my-portfolio/)

---

## Research interests

Medical image segmentation and detection; weak supervision from clinical text; robustness and validation of machine learning under distribution shift; uncertainty quantification, calibration and conformal prediction; explainability tested for faithfulness rather than assumed.

The question running through most of this work is narrow. When a model performs well on held-out data, has it learned the pathology, or a correlate of the pathology — the scanner, the hospital, the referral pattern, the fact that sicker patients are imaged on a different machine? Each project below is an attempt to answer that for one task, using external validation, attribution testing and deliberately strong simple baselines. Where the honest answer is that a shortcut wins, that is reported as the finding.

## Publications

1. **Bollepalli, S. S. H.** (2026). Region-Aware Residual Encoder nnU-Net for Multi-Region Brain Metastasis Segmentation. In *Medical Image Computing and Computer Assisted Intervention — MICCAI 2026 Workshops and Challenges*, Lecture Notes in Computer Science, vol. 17253. Springer Nature Switzerland.
   [[Paper]](https://papers.miccai.org/miccai-2026-sat/paper/BraTS_METS_008.pdf) · [[Abstract]](https://papers.miccai.org/miccai-2026-sat/BraTS_METS_008.html)

## Software and data

1. **Bollepalli, S. S. H.** (2026). *TRUST-ADMET* [Software]. Zenodo. https://doi.org/10.5281/zenodo.20997791

## Research projects

**Region-aware segmentation of brain metastases** — BraTS-METS 2026<br/>
Postoperative resection cavities are small, low-contrast, morphologically heterogeneous and underrepresented in the training data, and a standard nnU-Net delineates them poorly. I implemented a region-aware framework in nnU-Net v2 with a Residual Encoder backbone and an asymmetric Tversky–Binary Cross-Entropy objective predicting whole tumour, tumour core, enhancing tumour and resection cavity jointly, then averaged five independently trained folds in probability space before applying region-specific thresholds, logical consistency rules and connected-component filtering. Evaluated on the official BraTS 2026 validation platform, resection cavity instance F1 rose from 0.238 to 0.586, lesion-wise Dice from 0.459 to 0.578, and HD95 fell from 137.59 mm to 88.10 mm, with smaller gains on the other three regions. [Paper](https://papers.miccai.org/miccai-2026-sat/paper/BraTS_METS_008.pdf) · [Code](https://github.com/sshemanth/brats2026)

**Cavity-focused sampling with a transformer backbone** — brats-mets-primus-rc
<br/>
A complementary approach to the same failure: instead of changing the loss, change what the model sees. A Primus V3-S transformer with cavity-weighted patch sampling, ensembled with the CNN in probability space. Resection cavity Dice rose from 0.184 to 0.495 and lesion F1 reached 0.80. A patient-level bootstrap gives a 95% interval of 0.005–0.065 on the gain, which is wide enough to be worth stating rather than hiding. [Code](https://github.com/sshemanth/brats-mets-primus-rc)

**Knee MRI findings without expert image labels** — knee-mri-weak-supervision
<br/>
Twelve findings, no expert-labelled training images. Three independent labellers — a rule-based parser with negation handling, MedGemma-4B and Qwen 27B — score free-text radiology reports in six languages, and their outputs are fused into soft labels supervising a 2.5D ConvNeXt with one attention map per finding. The 58 expert-labelled studies are never trained on; they select the epoch. Macro AUC reached 0.880 on the hidden test set and 0.863 on the expert-labelled set. [Code](https://github.com/sshemanth/knee-mri-weak-supervision)

**Does an ECG model read the atrium?** — af-ecg-xai
<br/>
Atrial fibrillation detection trained on PTB-XL and tested without retuning on Chapman-Shaoxing and Georgia. Six attribution methods, occlusion analysis and counterfactual edits, evaluated against a model that sees only RR intervals. The point is not the AUROC; it is whether the attribution localises to atrial activity or to rhythm regularity that a two-number baseline already captures. [Code](https://github.com/sshemanth/af-ecg-xai)

**Trust-aware molecular property prediction** — TRUST-ADMET<br/>
Six model families over fingerprints, graphs and SMILES tokens, with calibration, applicability domain, conformal prediction and uncertainty as model outputs rather than a discussion section. External AUROC exceeds 0.91 after removing 1,325 molecules overlapping the training set. Released as a CLI, FastAPI service and Gradio interface. [Code](https://github.com/sshemanth/trust-admet) · [DOI](https://doi.org/10.5281/zenodo.20997791)

**Rare-class skin lesion diagnosis under domain shift** — multimodal-lesion-diagnosis
<br/>
Dual-image and metadata fusion for MILK10k with rare-class oversampling and a masked-label loss. Official score 0.515. Local out-of-fold estimates were considerably higher and did not survive the shift to the official test distribution; that gap is the written finding rather than an omission. [Code](https://github.com/sshemanth/multimodal-lesion-diagnosis)

## Code and data availability

From repositories with an open licence:

- nnU-Net v2 trainer implementing the region-aware Tversky + BCE objective — [`nnUNetTrainerCoreCavityV3ResEncL.py`](https://github.com/sshemanth/brats-mets-primus-rc/blob/main/nnunet_trainers/nnUNetTrainerCoreCavityV3ResEncL.py)
- Primus V3-S trainer with cavity-weighted patch oversampling — [`nnUNetTrainerPrimusV3S_RegionAwareRC.py`](https://github.com/sshemanth/brats-mets-primus-rc/blob/main/nnunet_trainers/nnUNetTrainerPrimusV3S_RegionAwareRC.py)
- Five-fold BraTS-METS splits grouped by patient, with no patient in both training and validation — [`splits_final_grouped.json`](https://github.com/sshemanth/brats-mets-primus-rc/blob/main/results/fold0/splits_final_grouped.json)
- Rule-based knee MRI report labeller, six languages, with negation handling — [`regex_labeler.py`](https://github.com/sshemanth/knee-mri-weak-supervision/blob/main/labelling/regex_labeler.py)
- Applicability domain, conformal prediction and uncertainty modules — [`trust_admet/trust`](https://github.com/sshemanth/trust-admet/tree/main/src/trust_admet/trust)

## Education

**Master of Artificial Intelligence** — University of Technology Sydney, 2025–2027 (expected); coursework completed<br/>
**B.Tech in Computer Science** — JNTU Kakinada, 2024

## Method notes

- External test data is never used for training, threshold selection or model selection. Thresholds and seeds are fixed before the test set is touched, and each evaluation is fingerprinted with a SHA-256 hash of the model files.
- Splits are grouped by patient, with longitudinal checks and explicit train-overlap removal where the data permit it.
- Every result is reported against a baseline simple enough to beat, and negative results are retained.

---

<sub>Python · PyTorch · nnU-Net v2 · MONAI · timm · scikit-learn · RDKit · Docker · Weights & Biases</sub>
