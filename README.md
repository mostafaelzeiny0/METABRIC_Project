# Breast Cancer Molecular Subtype Classification with METABRIC

Leakage-controlled prediction of five curated PAM50 labels using non-PAM50 gene-expression features.

**Course:** Selected Topics in AI, New Giza University  
**Authors:** Mostafa Elzeiny and Gamal Mohamed  
**Status:** Completed Phase 2 research project; exploratory and research use only.

## Project overview

This project evaluates whether five curated METABRIC PAM50 subtype labels can be predicted from gene-expression features after removing the mapped PAM50 signature genes. The work compares classical machine-learning models with a research-inspired one-dimensional convolutional neural network (1D-CNN), evaluates frozen classical champion and challenger models on a held-out test partition, and examines the champion with restricted Kernel SHAP explanations.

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

The seeded stratified split uses 1,228 training samples, 264 validation samples, and 264 test samples (70/15/15; random seed 42). Median imputation is fitted on training data only. Scaling and feature selection are fitted within the model pipelines.

## Methodology

1. Audit METABRIC expression files and clinical annotations; match sample identifiers and curated PAM50 labels.
2. Consolidate duplicate gene symbols, check cohort quality, and create reference and primary feature branches.
3. Remove the mapped PAM50 genes from the primary branch and split the cohort before fitting preprocessing.
4. Compare majority-class and stratified-random baselines.
5. Evaluate Elastic-Net Logistic Regression, Linear SVM, RBF SVM, Random Forest, and XGBoost using validation data. Candidate selection uses macro-F1.
6. Evaluate a research-inspired 1D-CNN separately on the training and validation partitions.
7. Freeze the validation champion and challenger, then evaluate them once on the held-out test partition.
8. Apply restricted Kernel SHAP to four held-out cases for the frozen RBF SVM champion.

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

### Explainability

Kernel SHAP was applied to four held-out cases using a restricted panel of 20 genes from the champion model’s 500 selected features, with the remaining selected inputs held at their training-partition medians. The reported SHAP additivity reconstruction error was zero. The Spearman correlation between two training-background gene-importance rankings was 0.6962, indicating background sensitivity. These attributions describe model behavior and are not evidence of causal or clinical biomarkers.

## Repository contents

- `notebooks/` contains the seven project notebooks in workflow order. Saved notebook outputs are preserved.
- `results/data_audit/` contains the audit summary, data manifest, and PAM50 mapping.
- `results/preprocessing/` contains the train/validation/test split and preprocessing manifest.
- `results/baseline/` contains baseline summaries, per-class reports, and confusion matrices.
- `results/main_models/`, `results/final_evaluation/`, and `results/explainability/` are retained as navigation sections. Those results are preserved in the corresponding notebook outputs, MLflow export, screenshots, and paper rather than as separate output bundles.
- `mlflow_evidence/screenshots/` contains the seven experiment and model-registry screenshots.
- `mlflow_evidence/METABRIC_All_MLflow_Runs.csv` preserves the supplied full export snapshot. It contains 32 unique runs: 27 `FINISHED`, 4 `RUNNING`, and 1 `FAILED` at export time.
- `mlflow_evidence/METABRIC_All_MLflow_Runs_Finished.csv` is a filtered view containing the 27 rows whose status is `FINISHED`; the original export is retained unchanged.
- `mlflow_evidence/mlflow_baseline_run_table.csv` contains the two baseline runs once.
- `paper/METABRIC_Final_Research_Paper_Final.pdf` is the final research paper.

Raw expression matrices, preprocessing archives, SQLite tracking databases, and fitted model files are omitted. They are large or reproducible intermediate artifacts; obtain the dataset from its source and follow the notebooks instead.

## Reproducing the workflow

The notebooks were authored for Google Colab and Google Drive. To reproduce the workflow:

1. Obtain the METABRIC study files from the linked cBioPortal source and review its current access and data-use conditions.
2. Open the notebooks in Google Colab and mount Google Drive.
3. Run notebooks in numeric order: data audit, preprocessing, baseline models, resumable main models, research-inspired 1D-CNN, final test evaluation, and SHAP explainability.
4. Keep the generated audit, preprocessing, model, and MLflow outputs in the project folder structure expected by the notebooks. Notebook 04 uses the persistent MLflow database and saved candidate outputs to resume work.
5. Do not use the held-out test partition for fitting, preprocessing, tuning, or model selection.

The notebooks install or import their Python dependencies in the notebook environment. Re-running training may take substantial time and requires the source data and prior-stage outputs.

## Limitations

- All performance estimates come from one internal stratified METABRIC split; there is no external cohort validation.
- PAM50 annotations are the prediction target, not an independent clinical ground truth. Excluding mapped signature genes reduces direct circularity but cannot remove all correlated expression signals.
- Repeated validation comparisons can overfit the validation partition. The test set is one held-out sample of 264 cases, including 22 Normal-like cases.
- The 1D-CNN is a research-inspired adaptation. The order of gene-expression columns does not imply a meaningful local spatial or genomic neighborhood.
- SHAP used an approximate KernelExplainer, a 25-sample background, four test cases, and a restricted 20-feature perturbation. Its rankings were sensitive to background choice.
- The project does not establish prospective validity, clinical utility, causal mechanisms, or diagnostic use.

See the final paper for the full study design, detailed results, references, and discussion of limitations.

