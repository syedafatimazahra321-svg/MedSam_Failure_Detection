# Four-Day Research Paper Sprint

**Project:** Trustworthy Medical Image Segmentation with Foundation Models: Uncertainty-Guided Prompt Consistency for Automatic Failure Detection  
**Deadline:** Four days from the date the team starts this sprint  
**Status:** Emergency, minimum-viable research-paper plan

---

## 0. The honest situation

The project proposal and 25 November 2026 progress slides describe a planned pipeline. The available files do **not** establish that the experiments have been completed or that any performance results exist.

The slides propose:
- Frozen MedSAM ViT-B.
- Kvasir-SEG as the primary/in-domain dataset and CVC-ClinicDB as cross-dataset evaluation.
- Five box-jitter scales: 2%, 5%, 10%, 15%, and 20%.
- 16 perturbed boxes per scale.
- UPSP as the area under a disagreement-versus-jitter-scale curve.
- Failure defined primarily as original-prompt Dice < 0.80.
- AUROC, AUPRC and risk-coverage evaluation.
- Comparisons with entropy, IoU confidence, single-scale jitter and test-time augmentation.

These are **planned methods**, not results. The team has said that the earlier progress presentation overstated actual progress. Do not repeat that mistake in the paper.

**Four-day objective:** Produce the strongest paper that can be supported by real, reproducible evidence. If the full method does not run, write an honest pilot/feasibility study or a methods-and-protocol paper, subject to the instructor's requirements. Never fabricate tables, metrics, citations, code execution, or dataset downloads.

---

## 1. Freeze the scope now

### Primary research question

> On a reproducible subset of Kvasir-SEG, does disagreement among MedSAM masks generated from progressively perturbed bounding-box prompts provide a useful signal for identifying low-Dice segmentation outputs?

### Minimum viable experiment

1. Load pretrained MedSAM ViT-B without fine-tuning.
2. Load a small, fixed subset of Kvasir-SEG image/mask pairs.
3. Derive a bounding box from each ground-truth mask to simulate an ideal initial prompt. Clearly disclose this is an oracle-derived prompt.
4. Run MedSAM with the original box and record its predicted mask.
5. Perturb the box at a small number of scales and generate multiple masks per scale.
6. Compute pairwise mask disagreement at each scale.
7. Calculate an aggregate prompt-sensitivity score.
8. Calculate original-prompt Dice using ground truth and label failures using the predeclared threshold.
9. Test whether the prompt-sensitivity score ranks failures above non-failures. Report AUROC/AUPRC only if there are enough examples and both classes are present.
10. Compare with a single-scale disagreement baseline if time permits.

### Reduce the plan if needed

- Start with 20–50 images as a pipeline smoke test.
- If it works, expand to the largest subset the available GPU/time can support.
- Use fewer perturbations per scale if necessary; disclose the actual number.
- If the full five-scale, 16-prompts-per-scale plan is infeasible, do not imply it was completed.
- CVC-ClinicDB, image corruptions, conformal calibration, TTA and multiple advanced baselines are optional extensions, not prerequisites for the minimum viable paper.
- Do not claim cross-dataset generalization without actual CVC experiments.
- Do not call a dataset zero-shot/unseen until possible overlap with MedSAM training data has been investigated. “Frozen, not fine-tuned on our evaluation subset” is safer and more precise.

### Critical terminology correction

The guide uses UPSP inconsistently: the slides call it “Uncertainty-Guided Prompt Sensitivity Profile,” while the Roman Urdu guide also describes it as “Prompt-Sensitivity Profile Area.” Pick one name and define it once. A safe descriptive name is **multi-scale prompt-sensitivity area (UPSP, as used in the project plan)**. Do not imply it is an established standard metric.

---

## 2. Four-day work plan

## Day 1 — Make the pipeline run

**Goal:** One image goes through MedSAM successfully, and the team has verified data and environment.

### Tasks
- Confirm the GitHub repository URL, branch, current files, and who has write access.
- Create a clean project structure:
  ```
  research-paper/
    research_paper.md
    datasets.md
    README.md
    requirements.txt
    src/
    notebooks/
    results/
    figures/
    references/
  ```
- Select Google Colab or another environment with a compatible GPU. Do not waste hours switching environments.
- Download or access the official Kvasir-SEG dataset.
- Verify image-mask pairing and inspect 5–10 examples visually.
- Follow the official MedSAM repository instructions for the correct checkpoint, dependencies and inference code.
- Run inference on one image, then 5 images.
- Save the actual predicted masks, logs, environment details and screenshots/output files.

### Day 1 deliverables
- Working environment or a documented blocker.
- Dataset subset manifest (filenames, not just a random claim about sample count).
- One or more genuine MedSAM predictions.
- A short README with exact setup and run commands.
- No performance claims yet unless Dice has genuinely been calculated.

### AI prompt for Day 1
> You are a senior machine-learning engineer helping beginners reproduce MedSAM inference. Inspect the repository and the official MedSAM instructions I provide. Do not invent APIs, file paths, checkpoint names or commands. Give us exact step-by-step instructions for Google Colab. First make inference work on ONE Kvasir-SEG image and its ground-truth mask. Explain every required file and command. If something is incompatible, diagnose it rather than silently changing the method. Do not fine-tune MedSAM. At the end, list the files and outputs actually created and the commands used.

---

## Day 2 — Implement the smallest valid experiment

**Goal:** Generate predictions, prompt perturbations and real evaluation measurements on a fixed subset.

### Tasks
- Lock the subset and random seed. Save the list of filenames.
- Derive the initial bounding box from each ground-truth mask. State explicitly that this is an oracle-derived prompt and does not represent a fully automatic clinical prompt.
- Implement perturbations of the box. Keep coordinates valid and ensure boxes do not become empty or leave the image.
- Run original prompt inference and jittered prompt inference.
- Save masks and per-image records.
- Compute Dice for the original prompt.
- Compute disagreement. The project guide defines:
  - Mean pairwise Dice between masks at a jitter scale.
  - Disagreement at that scale = 1 − mean pairwise Dice.
  - UPSP = area under disagreement-versus-jitter-scale curve.
- Label a failure when original-prompt Dice < 0.80, following the selected slide/method plan. Mention that 0.80 is a study threshold, not a clinical standard.
- Check class counts. If every sample is a failure or every sample is a success, AUROC is not meaningful.

### Day 2 deliverables
- Reproducible script/notebook.
- Saved prediction masks.
- CSV with image ID, Dice, failure label, disagreement per scale and UPSP.
- A small visual figure showing image, ground truth and prediction.
- Record actual sample count, failed runs and exclusions.

### AI prompt for Day 2
> Act as a careful research engineer. Review this existing notebook/code and make the minimum changes needed to implement the experiment described in research_paper.md. Preserve the frozen MedSAM weights. Implement box jitter at the scales and repetition counts we can actually afford. Use a fixed random seed and save all per-image outputs to CSV. Implement Dice, pairwise mask Dice, disagreement = 1 − mean pairwise Dice, and numerical area under the disagreement-versus-scale curve. Add tests for coordinate bounds, empty masks and image-mask pairing. Do not invent results. Show us how to run a tiny test first, then the full selected subset.

---

## Day 3 — Evaluate, check and write the results

**Goal:** Verify the data, produce honest tables/figures and complete the paper draft.

### Tasks
- Re-run the pipeline on a few images to check reproducibility.
- Verify that all CSV values are finite and within expected ranges.
- Check that higher UPSP values are not automatically assumed to mean failures; test the relationship.
- Calculate AUROC and AUPRC only if the dataset has both failure and non-failure cases. Include the number of positives and negatives.
- Compare UPSP with a single-scale disagreement baseline if implemented.
- If possible, calculate confidence intervals using a documented bootstrap procedure. If not, say uncertainty intervals were not estimated.
- Make a scatter plot of UPSP versus Dice and a disagreement-versus-jitter-scale plot.
- Write Methods and Results from the actual code and CSV, not from the proposal.
- Complete related work, citing original papers and checking exact metadata.

### Day 3 deliverables
- Results CSV and a copy of the exact configuration/seed.
- At least one results table and one useful figure, if data exists.
- Full paper draft with placeholders only where information is genuinely missing.
- Limitations section.

### AI prompt for Day 3
> Act as a skeptical research statistician. Inspect the actual CSV and code outputs I upload. First validate sample counts, missing values, duplicate IDs, class balance, metric ranges and whether the failure labels were computed from the declared threshold. Then calculate only metrics justified by the data. Explain each metric and its limitations. Generate tables and plots from the actual data. Never fill missing values with invented numbers, never claim statistical significance without a valid test, and clearly flag any result that cannot be interpreted.

---

## Day 4 — Audit, finalize and submit

**Goal:** A consistent paper, reproducible repository and no unsupported claims.

### Tasks
- Verify every reference title, author list, year, venue and DOI/arXiv ID against the publisher, proceedings or arXiv record.
- Check that every in-text citation appears in References and vice versa.
- Check all numbers in Abstract, Results, tables and figures against the saved CSV.
- Remove claims about experiments not performed: CVC generalization, corruption robustness, conformal guarantees, superiority over baselines, clinical usefulness, etc.
- Clearly state the sample size and subset-selection method.
- Include code link, environment, checkpoint source, random seed and limitations.
- Ask one team member to read the paper as a skeptical reviewer: “Can I reproduce every claim from the repository?”
- Export the required format and inspect the final PDF page by page.
- Submit before the deadline; do not spend the final hour polishing minor wording.

### AI prompt for Day 4
> Act as a strict peer reviewer and research-integrity auditor. Audit the complete paper, GitHub repository, result CSVs, plots and references. For every quantitative claim, identify the exact source file/column/row or figure supporting it. Flag unsupported claims, mismatched numbers, incorrect citations, missing methods, data leakage risks, ambiguous terminology and conclusions stronger than the evidence. Do not rewrite unsupported claims as if they were true. Give a prioritized list of corrections, then help edit the paper without changing the underlying results.

---

## 3. Three-person division of labour

All three people should understand the research question, the MedSAM pipeline and the final results. Divide execution, not responsibility for understanding.

| Person | Main responsibility | Required output |
|---|---|---|
| Person 1 | MedSAM environment, checkpoint, inference and debugging | Working inference code and saved masks |
| Person 2 | Dataset, image-mask verification, prompts and perturbations | Fixed manifest, prompt code and data checks |
| Person 3 | Metrics, evaluation, figures, references and paper integration | Validated CSV, plots, citation audit and paper draft |

**Daily rule:** At the end of each day, merge the work into GitHub. Do not let three separate notebooks become three incompatible implementations.

If one task blocks for more than 60–90 minutes, reduce the scope or ask AI to diagnose the exact error. Do not spend half a day trying random package versions.

---

## 4. How to use AI without letting it ruin the paper

Use AI for:
- Explaining unfamiliar code and research concepts.
- Writing small functions and unit tests.
- Debugging actual error messages.
- Summarizing papers you provide.
- Drafting Methods from the implementation you actually ran.
- Creating plots and tables from real CSV files.
- Checking consistency and grammar.

Do not use AI to:
- Invent experimental results.
- Claim it downloaded data or ran code when it did not.
- Invent citations, DOI numbers or paper findings.
- Write a Methods section describing steps that were never implemented.
- Claim a model is clinically validated.
- Describe a planned experiment as completed.

**Best workflow:** Give the AI one task, the exact files/code, and a clear expected output. Ask it to explain changes. Run the code yourself, inspect the output, and commit the working version.

---

## 5. Paper structure and suggested length

Follow the instructor's required template and page limit first. If none is prescribed, a compact structure is:

1. Abstract
2. Introduction
3. Related Work
4. Research Question and Contributions
5. Dataset
6. Methodology
7. Experimental Setup
8. Results
9. Discussion
10. Limitations
11. Conclusion
12. References

The Results section must describe only experiments that were actually run. If the experiment does not work, report the implementation and feasibility limitations transparently, and ask the instructor whether a protocol/feasibility paper is acceptable.

### Suggested contribution wording

> We investigate whether the sensitivity of a frozen medical image segmentation model to controlled bounding-box perturbations can provide a label-free signal of segmentation reliability. We construct a multi-scale prompt-disagreement profile and evaluate its association with ground-truth segmentation quality on a defined Kvasir-SEG subset.

This describes an investigation, not a proven improvement or a claim of first-ever novelty.

---

## 6. Non-negotiable experimental details to report

- MedSAM checkpoint and backbone variant.
- Exact source code/repository version.
- Hardware, software versions and inference settings.
- Dataset version and exact subset manifest.
- Image-mask pairing and exclusions.
- How the initial box was generated.
- Jitter formula, scales, number of perturbations and random seed.
- Whether the same image embedding was cached.
- Mask post-processing and thresholding.
- Dice implementation and failure threshold.
- Exact UPSP numerical integration method.
- Baselines actually implemented.
- Number of images, failures and non-failures.
- Missing runs and any deviations from the planned protocol.

### Important limitation: oracle-derived boxes

If the initial box is calculated from the ground-truth mask, the prompt is not an independent user-provided prompt. This is a controlled experiment for studying sensitivity, not a demonstration of a fully automatic real-world workflow. State this limitation clearly.

### Important limitation: sample size

A tiny subset can demonstrate pipeline feasibility but may not support strong general claims. Report the sample size prominently and avoid overinterpreting AUROC/AUPRC from a small or imbalanced sample.

---

## 7. Immediate first action

Create a GitHub issue or task called **Day 1 — Reproducible MedSAM inference**. One person should own it. Do not start writing performance claims until a real prediction and its corresponding evaluation output exist.

**Definition of done:** another team member can follow the repository instructions, run the same selected image, and reproduce the saved output.
