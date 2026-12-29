# 1. Telco churn: do we even need the advanced model?

A telecom company wants to call the customers most likely to leave. This notebook starts with no model at all, climbs step by step to XGBoost, and asks the same question each time: **did we gain enough to justify the extra complexity?**

| | |
|---|---|
| **Notebook** | [`01_telco_churn.ipynb`](01_telco_churn.ipynb) |
| **Target** | Binary: the customer leaves or stays (27% leave) |
| **Data** | 7,043 customers, 21 columns |
| **Main metric** | PR-AUC, always next to its baseline |
| **Models** | Logistic regression, decision tree, random forest, AdaBoost, XGBoost |

## What you will learn

- Work out *why* a value is missing before filling it
- Split the data, and see what different train/test percentages do to the score
- Spot overfitting by reading train and validation scores side by side
- Decide how many cross-validation folds are worth running
- Recognise data leakage, and prevent it with a pipeline
- Save your work with `git add`, `git commit` and `git push`

## Get the data

Nothing to download. The notebook reads the file from [IBM's public repository](https://github.com/IBM/telco-customer-churn-on-icp4d), so you only need an internet connection.
Nevertheless this can be downloaded if wanted. Just like I did.

## Run it

```bash
pip install jupyterlab pandas scikit-learn xgboost matplotlib
jupyter lab 01_telco_churn.ipynb
```

Then choose **Run > Run All Cells**. It takes about a minute.

XGBoost needs 64-bit Python. If yours is 32-bit, open the notebook in [Google Colab](https://colab.research.google.com).

## How to work through it

<details>
<summary><b>Results (spoilers: run the notebook first)</b></summary>

| Test set | Logistic regression | XGBoost (tuned) |
|---|---|---|
| PR-AUC (random = 0.27) | 0.634 | 0.665 |
| Leavers reached per 1,000 customers, with 200 calls | 132 | 134 |

- XGBoost with default settings **lost** to logistic regression in cross-validation (0.629 against 0.662).
- After tuning it has a small, real lead in PR-AUC, but the company would reach almost the same people.
- Calling at random reaches about 53. Most of the value came from having *any* sensible model.
- Oversampling before the split raised ROC-AUC from 0.82 to a false 0.97.

</details>

## Tested with

Python 3.13, pandas 3.0, scikit-learn 1.9, XGBoost 3.5. Other versions may change the last decimals.

## Data source

Telco Customer Churn, an IBM sample dataset about a fictional company.
