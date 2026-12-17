# Diabetes prediction: Random Forest vs XGBoost

This project compares Random Forest and XGBoost using two separate Google Colab workflows. Each notebook cleans the same Excel workbook, produces exploratory plots, and evaluates both models on stratified 80/20 and 70/30 splits.

## Notebooks

- [ChatGPT workflow](Srujanah_Chatgpt_ML.ipynb)
- [Claude workflow](Srujanah_Claude.ipynb)

## Run either workflow

1. Download `MLNN_assignment_data_2026A.xlsx` from the module assignment page on Canvas. Keep the original filename.
2. Download the notebook from this repository and open it in Google Colab using **File → Upload notebook**.
3. In the Colab Files pane, upload the Excel workbook so it appears at `/content/MLNN_assignment_data_2026A.xlsx`. Do this separately for each notebook session.
4. If the notebook does not have a setup cell and an import fails, run this in a code cell at the top:

   ```python
   %pip install -q pandas openpyxl numpy matplotlib scikit-learn xgboost
   ```

5. Select **Runtime → Run all**. A cleaned CSV is generated from the workbook; you do not need to upload one. If your copy contains a separate cross-notebook CSV comparison, that check is optional and is not part of model training.

## What to check

Both workflows should keep 768 rows after cleaning: 500 negative and 268 positive. Each produces three exploratory plots and four test-score rows (two models × two splits), plus confusion matrices and XGBoost training/validation curves.

| Workflow | Cleaning and EDA outputs | Model outputs |
|---|---|---|
| ChatGPT | `/content/MLNN_assignment_data_2026A_cleaned.csv` and three PNGs in `/content/` | `/content/model_comparison_outputs/`, including `model_test_scores.csv` |
| Claude | `/content/cleaning_outputs/`, including `cleaned_data.csv` and three PNGs | `/content/modelling_outputs/`, including `test_metrics.csv` |

## Reference test F1 scores

| Workflow | Split | Random Forest | XGBoost |
|---|---|---:|---:|
| ChatGPT | 80/20 | 0.6275 | 0.6346 |
| ChatGPT | 70/30 | 0.5753 | 0.5946 |
| Claude | 80/20 | 0.6000 | 0.6168 |
| Claude | 70/30 | 0.5828 | 0.6225 |

These are the scores from the assignment runs. The notebooks use seed 42. If a new run produces different results, check the workbook, the notebook version, and the installed library versions before comparing scores.
