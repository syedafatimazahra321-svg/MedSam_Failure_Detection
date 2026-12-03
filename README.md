# Uncertainty-Guided Prompt Consistency for Automatic Failure Detection in MedSAM

**Course:** Introduction to Deep Learning  
**Team (3 Members):** Mureeba Javied, Fatima Zahra, Zainab Naveed  
**Status:** Planning & methodology locked; experimental pipeline and actual results in progress (do not claim completed results until notebooks/logs are committed).

---

## 1. Research Goal & Question
We study **trustworthy medical image segmentation** using **frozen MedSAM (ViT-B)** on colonoscopy polyp images without fine-tuning the backbone. Because segmentation models can fail silently (producing plausible-looking masks with low overlap), we test whether **prompt sensitivity**—how much predicted masks change when the bounding-box prompt is perturbed across multiple scales—can flag potential failures without ground truth at inference time.

- **Primary Research Question:** Does the shape of MedSAM's mask disagreement across progressive box-jitter scales (summarized via **UPSP**, the area under the disagreement-vs.-scale curve) detect segmentation failures ($\text{Dice} < 0.80$) without ground truth better than single-scale jitter, pixel entropy, model IoU/confidence scores, and Test-Time Augmentation (TTA)—both in-domain and under dataset shift / image corruptions?
- **Secondary / Stretch Items:** Thresholding / conformal or risk-controlled accept-reject rules (RQ2), and ablations on prompt regimes (tight, loose, noisy), prompt types, or backbones (RQ3).

---

## 2. Datasets & Evaluation Plan
- **Kvasir-SEG** (`https://datasets.simula.no/kvasir-seg/`): 1,000 polyp images with masks and bounding boxes; planned for in-domain calibration/test splits.
- **CVC-ClinicDB** (`https://polyp.grand-challenge.org/CVCClinicDB/`): 612 colonoscopy frames with polyp masks; planned for cross-domain evaluation using sequence/block-aware splits to prevent video frame leakage.
- **Corruptions & Checks:** Synthetic endoscopic corruptions (blur, specular highlights, low light, JPEG compression), plus verifying MedSAM training-set overlap before making any "unseen/zero-shot" claims.
- **Planned Metrics & Baselines:** Failure defined as $\text{Dice} < 0.80$; evaluated via AUROC, AUPRC, and risk-coverage curves against entropy, IoU head, single-scale jitter, and TTA.

---

## 3. Key References
- **MedSAM:** Ma et al., *Nature Communications* (2024) — `https://doi.org/10.1038/s41467-024-44824-z`
- **Uncertainty of Vision Medical Foundation Models:** `https://doi.org/10.48550/arXiv.2608.30390`
- **Conformal Prediction for Image Segmentation Using Morphological Prediction Sets:** Mossina & Friedrich, MICCAI (2025) — `https://doi.org/10.1007/978-3-032-04965-0_8`

---

## 4. Honest Progress & Handoff Log (For New Chats)
- **Completed:** Problem framing, literature notes, UPSP & evaluation design, progress slides (`25 Nov 2026`), and Roman Urdu study guide.
- **Not Yet Done / In Progress:** Environment & MedSAM weights setup, dataset download & pair/sequence verification, box-jitter & UPSP implementation, baseline Dice, and all experimental result tables/plots.
- **Rule for Next Chat:** Always check actual files/outputs in this repo before stating any results; keep claims aligned with verified code and logs.
