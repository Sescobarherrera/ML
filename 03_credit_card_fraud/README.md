# 3. Credit card fraud: 99.8% accuracy and completely useless

Fewer than 2 in 1,000 card payments are fraud, so a model that never detects anything is right 99.8% of the time. This notebook replaces accuracy with a better question: **how much money do our mistakes cost?**

| | |
|---|---|
| **Notebook** | [`03_credit_card_fraud.ipynb`](03_credit_card_fraud.ipynb) |
| **Target** | Binary: fraud or not (0.17% fraud) |
| **Data** | 284,807 payments, 31 columns |
| **Main metrics** | PR-AUC, and cost in dollars |
| **Models** | Logistic regression, decision tree, random forest, XGBoost |

## What you will learn

- See why accuracy is useless when one class is very rare
- Remove repeated rows before splitting
- Use three sets: train, validation and test
- Stratify folds when there are very few positive cases
- Choose the decision threshold by cost instead of accepting 0.5
- Keep large files out of GitHub with `.gitignore`

## Get the data

1. Download the [Credit Card Fraud Detection dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) from Kaggle and unzip it.

```
03_credit_card_fraud/
├── .gitignore
├── 03_credit_card_fraud.ipynb
├── README.md
└── data/
    └── creditcard.csv
```

> **Do not commit the data.** The file is about 150 MB and GitHub rejects any file over 100 MB. The `.gitignore` in this folder already excludes it. Before you commit, run `git status` and check that `creditcard.csv` is not listed.

## Run it

```bash
pip install jupyterlab pandas scikit-learn xgboost matplotlib
jupyter lab 03_credit_card_fraud.ipynb
```

Then choose **Run > Run All Cells**. Allow a few minutes: the random forest is the slow part. XGBoost needs 64-bit Python.

## How to work through it

The cost of reviewing a flagged payment (**$5**) is invented for the exercise. Change it and see whether your decision changes.

<details>
<summary><b>Results (spoilers: run the notebook first)</b></summary>

| Cost on the test set | Threshold 0.5 | Best threshold from validation |
|---|---|---|
| Logistic regression | $9,086 | $4,550 |
| XGBoost | $5,110 | $4,314 |

Doing nothing costs $14,766.

- XGBoost is clearly better in PR-AUC (0.83 against 0.69 on the test set).
- Choosing the threshold saved the simple model about $4,500. Changing to XGBoost after that saved only about $240 more.
- The test set has just 95 frauds, so one expensive payment can change the order.

</details>

## Tested with

Python 3.13, pandas 3.0, scikit-learn 1.9, XGBoost 3.5. Other versions may change the last decimals.

## Data source

Credit Card Fraud Detection, published by the Machine Learning Group of the Université Libre de Bruxelles (ULB) with Worldline. Payments made in Europe over two days in September 2013. Columns `V1` to `V28` are anonymised.
