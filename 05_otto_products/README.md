# 5. Otto products: nine categories, and here boosting earns its place

An online retailer wants every product in the right category. There are nine of them, and some are much larger than others. After four notebooks full of doubts about the advanced model, this is the one where it clearly wins.

Last part of a five-notebook series for **AI for Business + Lab (IIN 3007E)** at USFQ.

| | |
|---|---|
| **Notebook** | [`05_otto_products.ipynb`](05_otto_products.ipynb) |
| **Target** | Multiclass: nine product categories |
| **Data** | 61,878 products, 93 anonymous features |
| **Main metric** | Macro F1 |
| **Models** | Logistic regression, decision tree, random forest, XGBoost, LightGBM |

## What you will learn

- Catch an ID column that knows the answer
- Use macro F1, so small categories count as much as large ones
- Read a confusion matrix
- Compare models on score *and* training time
- Use fewer folds when the data is large
- Work as a team with branches and pull requests on GitHub

## Get the data

1. Join the [Otto Group competition](https://www.kaggle.com/c/otto-group-product-classification-challenge) on Kaggle and accept its rules. Kaggle may ask you to verify your identity.
2. Download **`train.csv`** only. The other two files have no answers.
3. Rename it to `otto_train.csv` and put it in a folder called `data`, next to the notebook:

```
05_otto_products/
├── .gitignore
├── 05_otto_products.ipynb
├── README.md
└── data/
    └── otto_train.csv
```

> **Do not commit the data.** It is shared under the competition's own rules, so each student must download it. The `.gitignore` in this folder already excludes it.

## Run it

```bash
pip install jupyterlab pandas scikit-learn xgboost lightgbm matplotlib
jupyter lab 05_otto_products.ipynb
```

Then choose **Run > Run All Cells**. Allow a few minutes. XGBoost needs 64-bit Python.

## How to work through it

Cells marked **Predict first** ask you to write down what you expect before running them. The last section compares all five notebooks and has four exercises.

<details>
<summary><b>Results (spoilers: run the notebook first)</b></summary>

| Test set | Logistic regression | XGBoost |
|---|---|---|
| Macro F1 | 0.702 | 0.791 |
| Wrong category per 1,000 products | 234 | 176 |

- XGBoost makes **58 fewer mistakes per 1,000 products**, and most of the gain is in the difficult categories.
- The file is sorted by category, so a model that sees only the product ID gets 99.99% accuracy. That is leakage.
- LightGBM scored about the same as XGBoost and was slower in our run. Measure speed, do not assume it.

</details>

## Tested with

Python 3.13, pandas 3.0, scikit-learn 1.9, XGBoost 3.5, LightGBM 4.7. Other versions may change the last decimals.

## Data source

Otto Group Product Classification Challenge, Kaggle (2015).
