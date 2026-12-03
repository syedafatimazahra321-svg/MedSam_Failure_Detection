# Datasets for Trustworthy Medical Image Segmentation

**Project:** Uncertainty-Guided Prompt Consistency for Automatic Failure Detection  
**Purpose:** Document the datasets proposed for the project, their intended roles, preparation requirements and limitations.

---

## 1. Kvasir-SEG

**Official dataset page:** https://datasets.simula.no/kvasir-seg/

**Original dataset paper:**

Jha et al. (2020), *Kvasir-SEG: A Segmented Polyp Dataset*.

DOI: https://doi.org/10.1007/978-3-030-37734-2_37

### What it contains

The project slides and research guide describe Kvasir-SEG as containing:
- 1,000 colonoscopy images.
- Corresponding polyp segmentation masks.
- Bounding-box information / boxes that can be derived from masks.

Verify the downloaded archive and its actual folder structure before relying on these counts or file naming assumptions.

### Intended role in this project

Primary dataset for the minimum viable experiment:
- Test frozen MedSAM on a defined subset.
- Generate initial bounding-box prompts.
- Perturb prompts at controlled scales.
- Compare predicted masks with ground-truth masks.
- Calculate Dice and failure labels.
- Evaluate whether prompt disagreement is associated with low-Dice predictions.

### Preparation checklist

- [ ] Download from the official dataset page.
- [ ] Record the download date and dataset version/archive name.
- [ ] List all image files and mask files.
- [ ] Pair each image with its correct mask.
- [ ] Check image dimensions and mask dimensions.
- [ ] Check for missing, unreadable or duplicate files.
- [ ] Visualize at least 10 image-mask pairs.
- [ ] Confirm foreground/background mask encoding.
- [ ] Save a fixed subset manifest and random seed.
- [ ] Save any excluded filenames and reasons.

### Prompt generation

The project plan proposes using bounding boxes derived from ground-truth masks. This is an **oracle-derived prompt**: it is useful for a controlled experiment, but it is not the same as a box supplied independently by a user.

Document:
- How the mask is converted into box coordinates.
- Whether a margin is added.
- Coordinate order and image-size convention.
- How boxes are clipped to image boundaries.
- What happens for empty masks.

### Important limitations

- A small subset is suitable for pipeline testing, not broad generalization claims.
- Ground-truth-derived prompts may make the task easier than real user prompts.
- Verify whether Kvasir-SEG overlaps with MedSAM's training data before describing evaluation as unseen-domain or zero-shot.
- Report the exact subset size; do not automatically report the full dataset size as the experiment sample size.

---

## 2. CVC-ClinicDB

**Official Grand Challenge page:** https://polyp.grand-challenge.org/CVCClinicDB/

**Associated dataset reference:**

Bernal et al. (2015), *WM-DOVA Maps for Accurate Polyp Highlighting in Colonoscopy: Validation vs. Saliency Maps from Physicians*.

DOI: https://doi.org/10.1016/j.compmedimag.2015.02.007

**Additional dataset description:** https://pmc.ncbi.nlm.nih.gov/articles/PMC5549472/

### What it contains

The project slides and guide describe CVC-ClinicDB as containing:
- 612 colonoscopy frames.
- Corresponding polyp segmentation masks.

Confirm the exact archive contents and metadata after downloading. Do not assume that 612 frames represent 612 independent patients or independent videos.

### Intended role in this project

Originally proposed as a cross-dataset evaluation set:
- Evaluate a method developed on Kvasir-SEG on a different dataset.
- Examine how prompt sensitivity and failure detection behave under dataset shift.

### Preparation checklist

- [ ] Download from the official Grand Challenge page, subject to its access conditions.
- [ ] Record the exact archive/version.
- [ ] Pair frames with their corresponding masks.
- [ ] Inspect image-mask alignment.
- [ ] Identify sequence/video metadata if available.
- [ ] Avoid randomly splitting near-duplicate frames across calibration and test sets.
- [ ] Record any missing sequence information.
- [ ] Save a fixed manifest and exclusions.

### Important limitations

- Frames from the same video can be highly similar.
- Random frame-level splitting can cause leakage.
- Use sequence-wise grouping where reliable sequence IDs are available.
- Do not claim cross-domain generalization unless the experiment is actually run.
- The dataset's relationship to MedSAM's training data must be investigated before making an unseen-data claim.

**Four-day deadline recommendation:** Treat CVC-ClinicDB as optional. Complete a reproducible Kvasir-SEG experiment first. A poorly checked second dataset is less useful than one properly evaluated dataset.

---

## 3. Dataset roles at a glance

| Dataset | Proposed role | Priority for four-day deadline |
|---|---|---|
| Kvasir-SEG | Primary experiment and in-dataset evaluation | Essential |
| CVC-ClinicDB | Cross-dataset evaluation | Optional extension |

---

## 4. Data handling and reproducibility

For each experiment, record:
- Dataset name and source URL.
- Download date and archive/version.
- Total number of available images and masks.
- Number of successfully paired images.
- Number selected for the experiment.
- Selection method and random seed.
- Excluded files and reasons.
- Image dimensions and mask dimensions.
- Any preprocessing or resizing.
- Whether ground-truth masks were used to generate prompts.
- Whether ground-truth masks were used to calculate evaluation metrics.

Do not upload restricted dataset archives to a public GitHub repository unless the dataset license and terms explicitly allow redistribution. Prefer linking to the official download page and documenting setup instructions. Check the dataset's license/terms before redistributing images or masks.

### Suggested repository layout

```text
project/
├── datasets.md
├── research_paper.md
├── README.md
├── data/
│   └── README.md
├── manifests/
│   ├── kvasir_subset.csv
│   └── cvc_subset.csv
├── notebooks/
├── src/
├── results/
│   ├── metrics.csv
│   └── figures/
└── references/
```

Do not commit large dataset files, model checkpoints, patient-sensitive data, or files whose redistribution rights are unclear. Use `.gitignore` for local data and checkpoints.

---

## 5. What the team must not claim

- Do not say the full 1,000 Kvasir images were evaluated if only a subset was used.
- Do not say all 612 CVC frames were evaluated unless they were.
- Do not call a dataset unseen or zero-shot without checking training-data overlap.
- Do not claim cross-dataset generalization without CVC results.
- Do not call ground-truth-derived boxes real user prompts.
- Do not claim clinical validation.
- Do not report results without saved code, data manifest and output files.
