# When is an advanced model worth it?

Five hands-on notebooks the get a better grasp of the use of advanced ML models.

Each one takes a business problem, starts with the simplest possible model, and works up to boosting models such as XGBoost. The question is always the same:

> **Did we gain enough to justify the extra complexity?**

Sometimes the answer is yes, and sometimes it is no. Learning to tell the difference is the point of the series.

## The notebooks

Work through them in order. Each folder has its own README with the details.

| # | Notebook | Business question | Target | Main metric | Git skill |
|---|---|---|---|---|---|
| 1 | [Telco churn](01_telco_churn) | Which customers are about to leave? | Yes/no, 27% yes | PR-AUC | `add`, `commit`, `push` |
| 2 | [Bank marketing](02_bank_marketing) | Which clients should we call first? | Yes/no, 12% yes | PR-AUC, ROC-AUC | `diff`, `log` |
| 3 | [Credit card fraud](03_credit_card_fraud) | Which payments should we review? | Yes/no, 0.17% yes | PR-AUC, cost in dollars | `.gitignore` |
| 4 | [House prices](04_house_prices) | How much is this house worth? | A number | RMSE, MAE | Branches |
| 5 | [Otto products](05_otto_products) | Which category does this product belong to? | Nine categories | Macro F1 | Pull requests |

## What can you learn:

- **Choose a metric** that fits the target, and compare it with its baseline
- **Spot overfitting** by reading train and validation scores side by side
- **Prevent data leakage**, the mistake that looks like success
- **Use cross-validation** well, and decide how many folds are worth running
- **Turn a score into a business decision** that a manager can understand
- **Use Git and GitHub** to save, review and share your work

## Get started

You need Python (64-bit) and Git.

**1. Get your own copy.** On GitHub, click **Fork**. On your fork, click **Code**, copy the address, and run:

```bash
git clone <address-of-your-fork>
cd <name-of-the-repository>
```

**2. Create an environment and install the libraries.**

```bash
python3 -m venv .venv
source .venv/bin/activate        # on Windows: .venv\Scripts\activate
pip install jupyterlab pandas scikit-learn xgboost lightgbm matplotlib
```

On a Mac, if XGBoost or LightGBM complains about `libomp`, run `brew install libomp`.

**3. Open the first notebook.**

```bash
jupyter lab
```

Open `01_telco_churn/01_telco_churn.ipynb` and choose **Run > Run All Cells**, or run it cell by cell.

Prefer not to install anything? Upload a notebook to [Google Colab](https://colab.research.google.com). For notebooks 2, 3 and 5, upload the data file to a `data` folder there too.

## Get the data

The data files are not included in this repository. Where you need to download one, put it in a folder called `data` inside that notebook's folder.

| # | Source | What to do |
|---|---|---|
| 1 | [IBM sample data](https://github.com/IBM/telco-customer-churn-on-icp4d) | Nothing, it loads by itself |
| 2 | [Bank Marketing](https://www.kaggle.com/datasets/sonujha090/bank-marketing) | Save `bank-full.csv` as `02_bank_marketing/data/bank-full.csv` |
| 3 | [Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) | Save `creditcard.csv` as `03_credit_card_fraud/data/creditcard.csv` |
| 4 | [Ames housing](https://github.com/wblakecannon/ames) | Nothing, it loads by itself |
| 5 | [Otto Group competition](https://www.kaggle.com/c/otto-group-product-classification-challenge) | Join the competition, then save `train.csv` as `05_otto_products/data/otto_train.csv` |

> **Do not commit the data.** The fraud file is over GitHub's 100 MB limit, and the Otto data is shared under the competition's own rules. Run `git status` before every commit.

## How to work through a notebook

1. **Run and compare.** If you were wrong, work out why. That is where the learning is.
2. **Do the exercises** in the "Your turn" section.
3. **Commit your work**, one commit per exercise, with a message that says what changed.

The main results are in each folder's README, hidden under a "spoilers" heading. Try the notebook before you open it.

## Tested with

Python 3.13, pandas 3.0, scikit-learn 1.9, XGBoost 3.5 and LightGBM 4.7. You need scikit-learn 1.4 or newer. Other versions may change the last decimals.

## Credits

Prepared by Enrique Escobar, teaching assistant at USFQ. Each dataset belongs to its original authors, who are credited in the README of its folder.
