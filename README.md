# ENGG 680 Group 9 | Diet, lifestyle and current depressive symptoms in NHANES

How much do diet and lifestyle variables add to demographic predictors of current depressive symptoms? This project compares logistic regression, random forest and XGBoost on three predictor sets: demographics alone, demographics plus diet, and demographics plus lifestyle. Each notebook evaluates ordinary and class-balanced configurations. The binary outcome is a PHQ-9 score of 10 or higher.

## Data and project files

| File | Role |
| --- | --- |
| Training workbook · `NHANES_train_20261112_233643_788287.xlsx` | Cleaned NHANES 2017–March 2020 data used for model fitting, cross-validation and threshold selection. |
| Independent test workbook · `NHANES_test_20261112_233643_788287.xlsx` | Cleaned August 2021–August 2023 data used to evaluate the locked models. |
| Merged raw workbook · `NHANES_merged_raw.xlsx` | Source merge and file checks in the `All_data` and `File_checks` sheets. |
| Training EDA workbook · `NHANES_train_EDA_20261114_113517_887370.xlsx` | Descriptive checks, including class balance, predictor summaries and correlations. |
| [Test results and figures](output/) | Independent-test metrics, confusion matrices and ROC curves for all three algorithms. |

All four workbooks are supplied separately. Create a folder named `data/` at the repository root and place the two cleaned workbooks in `data/` using the exact filenames above. The merged raw workbook documents the source merge and is optional for running the models.

Use the `Data` sheets in the two cleaned workbooks. Their `Feature_dictionary` sheets define the columns. The notebooks start from the cleaned workbooks. Keep both filenames and the training row order intact to reproduce the shared fold assignments.

## Reproduce the analysis

1. Download or clone the repository. Start Jupyter in the repository root, alongside the notebooks and the `data/` and `output/` folders. The notebooks use pandas, NumPy, openpyxl, Matplotlib and scikit-learn. The XGBoost notebook also uses XGBoost and records scikit-learn 1.9.0 and XGBoost 3.4.1.
2. Run [logistic regression.ipynb](logistic%20regression.ipynb), [random forest.ipynb](random%20forest.ipynb) and [xg boost.ipynb](xg%20boost.ipynb) individually, each in a fresh kernel, from the first cell to the last. The default `data_dir` is the folder containing both cleaned workbooks. If running elsewhere, set `data_dir` in the loading cell and `output_dir` in the plotting cells to the appropriate paths. The output folder must be writable.
3. Check the split below using `SEQN` for participant ID and `depression_label == 1` for positive cases. All three notebooks use the same five stratified folds with shuffling and random seed 42. Fit and select settings on the training data, then evaluate the locked configurations on the independent test data.
4. To reproduce Table 3 of the report, use the final independent-test evaluation table in each notebook: Step 12 for logistic regression and XGBoost, and Step 11 for random forest. Match the predictor set and weighting shown in the report. The [combined CSV](output/independent_test_results.csv) collects the saved metrics and confusion counts for all 18 configurations. Test metrics are unweighted.

| Data check | Training | Independent test |
| --- | ---: | ---: |
| Unique participants | 6,334 | 3,714 |
| Positive cases | 552 | 424 |
| Negative cases | 5,782 | 3,290 |

The two workbooks share **0 participant IDs**.

## Worked check for Table 3

For the ordinary random forest using demographics plus lifestyle, the locked configuration used 300 trees, unrestricted depth, a minimum of 20 samples per leaf and square-root feature sampling. At a probability cutoff of **0.125**, the saved independent-test results were:

| Actual outcome | Predicted negative | Predicted positive |
| --- | ---: | ---: |
| PHQ-9 below 10 | 2,827 true negatives | 463 false positives |
| PHQ-9 of 10 or higher | 263 false negatives | 161 true positives |

At this cutoff, the model detected 161 of 424 positive cases (recall **0.3797**). Its precision was **0.2580**, F1 was **0.3073**, and accuracy was **0.8045**. Across cutoffs, its ROC AUC was **0.7256**.
