# 4. House prices: five houses that change everything

A real estate company wants a first price estimate for each house. The target is now a number, so the question becomes **how many dollars are we wrong by?** At first XGBoost crushes the linear models. Then we look at one fold.

| | |
|---|---|
| **Notebook** | [`04_house_prices.ipynb`](04_house_prices.ipynb) |
| **Target** | A number: sale price in dollars |
| **Data** | 2,930 houses sold in Ames, Iowa, with about 80 features |
| **Main metrics** | RMSE and MAE |
| **Models** | Linear and ridge regression, decision tree, random forest, XGBoost |

## What you will learn

- Tell "missing" apart from "the house does not have one"
- Read RMSE and MAE, and investigate when they disagree
- Look at each fold, not only at the average
- See underfitting and overfitting in one curve
- Stop XGBoost at the right moment with early stopping
- Experiment safely with Git branches

## Get the data

Nothing to download. The notebook reads the file from a [public GitHub copy](https://github.com/wblakecannon/ames), so you only need an internet connection.

## Run it

```bash
pip install jupyterlab pandas scikit-learn xgboost matplotlib
jupyter lab 04_house_prices.ipynb
```

Then choose **Run > Run All Cells**. It takes about a minute. You need scikit-learn 1.4 or newer, and XGBoost needs 64-bit Python.

## How to work through it

<details>
<summary><b>Results (spoilers: run the notebook first)</b></summary>

| RMSE on the test set | Ridge regression | XGBoost |
|---|---|---|
| All 586 houses | $39,664 | $27,370 |
| Without one huge house | $18,458 | $20,303 |

- One house decides which model wins.
- The typical error is almost the same: 5.3% for ridge and 4.9% for XGBoost.
- XGBoost is not much more accurate on normal houses, but it is much safer with strange ones.

</details>

## Tested with

Python 3.13, pandas 3.0, scikit-learn 1.9, XGBoost 3.5. Other versions may change the last decimals.

## Data source

D. De Cock (2011), *Ames, Iowa: Alternative to the Boston Housing Data as an End of Semester Regression Project*, Journal of Statistics Education.
