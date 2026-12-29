# 2. Bank marketing: a great score that falls apart in real life

A bank calls clients to offer a term deposit, and about one in nine says yes. Who should it call first? The first model looks excellent. This notebook shows two reasons not to believe it.

| | |
|---|---|
| **Notebook** | [`02_bank_marketing.ipynb`](02_bank_marketing.ipynb) |
| **Target** | Binary: the client signs up or not (12% yes) |
| **Data** | 45,211 clients, 17 columns, May 2008 to November 2010 |
| **Main metrics** | PR-AUC and ROC-AUC, and when to use each one |
| **Models** | Logistic regression, decision tree, random forest, XGBoost |

## What you will learn

- Find missing data that hides as `unknown` or `-1`
- Catch a column that does not exist yet when the decision is made
- Read PR-AUC against its baseline, and know when two PR-AUC values cannot be compared
- Compare a random split with a split by time
- Use `TimeSeriesSplit` for cross-validation
- Review your changes with `git diff` and `git log`

## Get the data

1. Download the [Bank Marketing dataset](https://www.kaggle.com/datasets/sonujha090/bank-marketing) from Kaggle and unzip it.
2. Download the `bank-full.csv` 

```
02_bank_marketing/
├── 02_bank_marketing.ipynb
├── README.md
└── data/
    └── bank-full.csv
```

Do not use `bank.csv`. It is a 10% sample of the same clients.

## Run it

```bash
pip install jupyterlab pandas scikit-learn xgboost matplotlib
jupyter lab 02_bank_marketing.ipynb
```

Then choose **Run > Run All Cells**. It takes less than a minute. XGBoost needs 64-bit Python.

## How to work through it

<details>
<summary><b>Results (spoilers: run the notebook first)</b></summary>

| ROC-AUC (random = 0.50) | Logistic regression | XGBoost |
|---|---|---|
| Random split | 0.77 | 0.81 |
| Trained on the past, tested on the future | 0.68 | 0.69 |

- `duration`, the length of the call, gives the answer away: you only know it after the call. Without it, XGBoost's PR-AUC falls from 0.64 to 0.47.
- The rows are in date order. The share of yes rises from 3% in the first tenth of the file to 47% in the last.
- With a random split XGBoost wins clearly. When predicting the newest clients the advantage disappears: calling 20% of them, logistic regression reaches 1,029 buyers and XGBoost 954.

</details>

## Tested with

Python 3.13, pandas 3.0, scikit-learn 1.9, XGBoost 3.5. Other versions may change the last decimals.

## Data source

S. Moro, P. Cortez and P. Rita (2014), *A data-driven approach to predict the success of bank telemarketing*, Decision Support Systems. Original dataset: UCI Machine Learning Repository.
