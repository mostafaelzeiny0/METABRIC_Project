# Breast Cancer Molecular Subtype Classification with METABRIC

Leakage-controlled prediction of five curated PAM50 labels using non-PAM50 gene-expression features.

**Course:** Selected Topics in AI, New Giza University  
**Authors:** Mostafa Elzeiny and Gamal Mohamed  

## Project overview

This project evaluates whether five curated METABRIC PAM50 subtype labels can be predicted from gene-expression features after removing the mapped PAM50 signature genes. The work compares classical machine-learning models with a research-inspired one-dimensional convolutional neural network (1D-CNN), evaluates frozen classical champion and challenger models on a held-out test partition, and explains both models with two methods: Kernel SHAP and LIME on the champion, and exact Linear SHAP on the challenger.

The task is reproduction of curated molecular labels. It does not establish an independent clinical diagnosis, clinical utility, causal gene effects, or treatment guidance.

## Dataset and cohort

Expression and clinical annotation data are sourced from the public METABRIC study through [cBioPortal](https://www.cbioportal.org/study/summary?id=brca_metabric) and the [cBioPortal datahub](https://github.com/cBioPortal/datahub/tree/master/public/brca_metabric). The source data and large intermediate matrices are not included in this repository.

The audited cohort contains 1,756 matched samples and 20,384 deduplicated expression features. The primary model branch excludes the 50 mapped PAM50 signature genes, leaving 20,334 features.

| PAM50 label | Samples |
|---|---:|
| Luminal A | 700 |
| Luminal B | 475 |
| HER2-enriched | 224 |
| Basal-like | 209 |
| Normal-like | 148 |
| **Total** | **1,756** |

METABRIC has 1,980 expression profiles. We exclude 218 claudin-low tumours (not a PAM50 class) and 6 not-classified tumours. Removing the 148 Normal-like tumours as well gives the 1,608-tumour, four-class cohort used in several other studies.

The seeded stratified split uses 1,228 training samples, 264 validation samples, and 264 test samples (70/15/15; random seed 42). Median imputation is fitted on training data only. Scaling and feature selection are fitted within the model pipelines.

## Methodology

1. Audit METABRIC expression files and clinical annotations; join the patient-level curated PAM50 labels to samples and match sample identifiers to expression profiles.
2. Consolidate duplicate gene symbols, check cohort quality, and create reference and primary feature branches.
3. Remove the mapped PAM50 genes from the primary branch and split the cohort before fitting preprocessing.
4. Compare majority-class and stratified-random baselines.
5. Evaluate Elastic-Net Logistic Regression, Linear SVM, RBF SVM, Random Forest, and XGBoost using validation data. Candidate selection uses macro-F1.
6. Evaluate a research-inspired 1D-CNN separately on the training and validation partitions.
7. Freeze the validation champion and challenger, then evaluate them once on the held-out test partition.
8. Explain the frozen champion on 29 class-stratified held-out cases with Kernel SHAP and LIME over all 500 selected genes, using a pairwise SVM margin as the explained output. Explain the challenger exactly with Linear SHAP over all 20,334 genes. Assess SHAP–LIME agreement, stability and deletion fidelity, and test how strongly explanatory genes correlate with the excluded PAM50 genes (Notebook 07). Notebook 06, a preliminary restricted-subset SHAP analysis, is retained as a superseded record.
9. Measure what removing the PAM50 genes costs: rerun the frozen pipelines with all genes, without the PAM50 genes, and with only the PAM50 genes, on 1,756 tumours (five classes) and 1,608 tumours (four classes), and compare with the closest earlier study on the same tumours and folds (Notebook 08).

The classical model comparison notebook is the resumable Notebook 04. It restores candidate results already recorded in the project’s Google Drive outputs and trains only candidates whose predictions and metrics are missing. The research-inspired CNN notebook is named `04b_METABRIC_Research_Inspired_1D_CNN.ipynb` in this repository.

## Results

Macro-F1 was the preselected primary metric because it weights all five classes equally. The RBF SVM was selected as champion based on validation macro-F1 (0.7700); Elastic-Net Logistic Regression was selected as challenger (0.7677).

### One-time final test evaluation

| Metric | RBF SVM (champion) | Elastic-Net Logistic Regression (challenger) |
|---|---:|---:|
| Accuracy | 0.7992 | **0.8144** |
| Balanced accuracy | **0.8254** | 0.7988 |
| Macro-F1 | **0.7982** | 0.7928 |
| Weighted-F1 | 0.8009 | **0.8146** |
| Macro precision | 0.7840 | **0.7884** |
| Macro recall | **0.8254** | 0.7988 |

The research-inspired 1D-CNN achieved a best validation macro-F1 of approximately 0.7190. A regularized variant achieved 0.7003. Neither exceeded the selected classical models; the CNN was not evaluated on the final test set.

### Cost of removing the PAM50 genes, and comparison with related work

Notebook 08 reruns the frozen pipelines without any tuning. It does not change the champion or the test result above. Macro-F1 from 5-fold cross-validation:

| Cohort | Model | All genes | PAM50 removed | Change (95% interval) | PAM50 genes only |
|---|---|---:|---:|---:|---:|
| 5 classes, 1,756 | RBF SVM | 0.791 | 0.790 | −0.002 (−0.009 to +0.006) | 0.803 |
| 5 classes, 1,756 | Elastic-Net LR | 0.791 | 0.788 | −0.003 (−0.011 to +0.004) | 0.804 |
| 4 classes, 1,608 | RBF SVM | 0.856 | 0.842 | −0.014 (−0.022 to −0.007) | 0.869 |
| 4 classes, 1,608 | Elastic-Net LR | 0.853 | 0.849 | −0.003 (−0.010 to +0.003) | 0.865 |

Changes are computed before rounding; intervals come from 2,000 paired bootstrap resamples.

The closest METABRIC study we found is [Gündoğdu, 2026](https://github.com/efegundogdu/Counterfactual-Subtype-Transitions-Breast-Cancer), a public code project that is not peer reviewed. On the same 1,608 tumours and the same folds, with the PAM50 genes removed:

| Model | Macro-F1 | Accuracy |
|---|---:|---:|
| Ours, RBF SVM | 0.842 | 0.851 |
| Ours, Elastic-Net LR | 0.849 | 0.858 |
| Gündoğdu, Random Forest | 0.845 | 0.855 |
| Gündoğdu, Elastic-Net LR | 0.841 | 0.850 |
| Gündoğdu, MLP | 0.824 | 0.826 |

Section 2 of the paper reviews 11 METABRIC studies: their cohorts, models, strengths, limitations and results, and why our cohort and architecture differ.

### Explainability

Notebook 07 explains the champion on 29 class-stratified test cases with Kernel SHAP and LIME, applied to the same output (the pairwise SVM margin between the predicted class and a competitor) over all 500 selected genes. The challenger is explained exactly with Linear SHAP over all 20,334 genes.

| Check | Result |
|---|---|
| SHAP–LIME agreement, per case | Spearman 0.76; 89% sign agreement on SHAP's top-20 genes |
| SHAP–LIME agreement, global | rank correlation 0.87; 16 of the top-20 genes shared |
| Deletion fidelity (reset top-10 genes to training median) | median 46% (SHAP) / 44% (LIME) of the margin removed, vs 1.7% for random genes |
| Decision flips (reset top-20 genes) | 38% of cases (both methods) vs 1.6% for random genes |
| SHAP stability, top-20 overlap | 0.78 across seeds; 0.64 across backgrounds |
| LIME fit and stability | mean local R² 0.91; top-10 overlap across seeds 0.85 |
| Champion vs challenger | 20 of the top-50 genes shared |

The leading genes mark cell lineage and tissue compartment: basal/myoepithelial (COL17A1, SYNM), luminal/ER-associated (SUSD3, ANXA9, KRT7), HER2-amplicon (PGAP3) and stromal/endothelial (CLDN5, MFAP4). Many are strong proxies of the excluded PAM50 genes; for example, PGAP3 correlates with ERBB2 at r = 0.87. Excluding the signature genes therefore does not remove the programmes they measure.

Notebook 06, the preliminary analysis, varied only 20 genes and held the other 480 at their medians. Notebook 07 shows that this restricted function agrees with the champion on only 40.5% of test cases, and that the default `l1_reg` setting forced half of its attributions to zero. Notebook 06 is kept unchanged as a record. These attributions describe model behaviour and are not evidence of causal or clinical biomarkers.

## Repository contents

- `notebooks/` contains the nine project notebooks in workflow order. Saved notebook outputs are preserved. Notebook 08 (`08_METABRIC_PAM50_Exclusion_Comparison.ipynb`) compares the pipeline with and without the PAM50 genes and with the closest earlier study. Notebook 07 (`07_METABRIC_SHAP_LIME_Explainability.ipynb`) is the main explainability analysis; Notebook 06 is the superseded preliminary version.
- `results/data_audit/` contains the audit summary, data manifest, and PAM50 mapping.
- `results/preprocessing/` contains the train/validation/test split and preprocessing manifest.
- `results/baseline/` contains baseline summaries, per-class reports, and confusion matrices.
- `results/explainability/` contains Notebook 07's outputs: per-case agreement, stability, deletion-fidelity and cross-model tables, global and class-specific gene rankings, the PAM50-proxy review, figures, and `explainability_summary.json`.
- `results/main_models/` contains the ten validation candidates, the seed check and the 1D-CNN validation scores, exported from the MLflow record.
- `results/final_evaluation/` contains the final test comparison, and the per-class report and confusion matrix of the champion and the challenger.
- `results/pam50_exclusion_comparison/` contains Notebook 08's outputs: with-and-without tables, per-class scores, the comparison with Gündoğdu (2026) and figures.
- `presentation/` contains the final slides as PDF.
- `requirements.txt` lists the library versions used.
- `mlflow_evidence/screenshots/` contains the seven experiment and model-registry screenshots.
- `mlflow_evidence/METABRIC_All_MLflow_Runs.csv` preserves the supplied full export snapshot. It contains 32 unique runs: 27 `FINISHED`, 4 `RUNNING`, and 1 `FAILED` at export time.
- `mlflow_evidence/METABRIC_All_MLflow_Runs_Finished.csv` is a filtered view containing the 27 rows whose status is `FINISHED`; the original export is retained unchanged.
- `mlflow_evidence/mlflow_baseline_run_table.csv` contains the two baseline runs once.
- `paper/METABRIC_Final_Research_Paper.pdf` is the final research paper; `paper/METABRIC_Final_Research_Paper.docx` is its editable source.

Raw expression matrices, preprocessing archives, SQLite tracking databases, and fitted model files are omitted. They are large or reproducible intermediate artifacts; obtain the dataset from its source and follow the notebooks instead.

## Reproducing the workflow

The notebooks were authored for Google Colab and Google Drive. To reproduce the workflow:

1. Obtain the METABRIC study files from the linked cBioPortal source and review its current access and data-use conditions.
2. Open the notebooks in Google Colab and mount Google Drive.
3. Run notebooks in numeric order: data audit, preprocessing, baseline models, resumable main models, research-inspired 1D-CNN, final test evaluation, SHAP/LIME explainability (Notebook 07; Notebook 06 is the superseded preliminary version), and the PAM50-exclusion comparison (Notebook 08). Notebook 07 takes about 60–70 minutes on a standard Colab CPU and caches its results, so an interrupted run resumes where it stopped. Notebook 08 also caches every model fit; the first run takes about three hours on a two-core CPU.
4. Keep the generated audit, preprocessing, model, and MLflow outputs in the project folder structure expected by the notebooks. Notebook 04 uses the persistent MLflow database and saved candidate outputs to resume work.
5. Do not use the held-out test partition for fitting, preprocessing, tuning, or model selection.

The notebooks install or import their Python dependencies in the notebook environment; `requirements.txt` lists the versions for a local setup. Re-running training may take substantial time and requires the source data and prior-stage outputs.

## Limitations

- All performance estimates come from METABRIC, and the main result from one internal stratified split; there is no external cohort validation. The Notebook 08 comparison was run after the final test evaluation and reuses the same tumours.
- PAM50 annotations are the prediction target, not an independent clinical ground truth. Excluding mapped signature genes reduces direct circularity but cannot remove all correlated expression signals.
- Repeated validation comparisons can overfit the validation partition. The test set is one held-out sample of 264 cases, including 22 Normal-like cases.
- The 1D-CNN is a research-inspired adaptation. The order of gene-expression columns does not imply a meaningful local spatial or genomic neighborhood.
- Explanations cover 29 test cases and use perturbation methods that assume feature independence, which can create unrealistic combinations of correlated genes. They explain a single pairwise contest rather than the full ten-vote decision, and rankings were sensitive to the background population (top-20 overlap 0.64).
- The project does not establish prospective validity, clinical utility, causal mechanisms, or diagnostic use.

See the final paper for the full study design, detailed results, references, and discussion of limitations.
