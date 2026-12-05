# Rossmann Sales Forecasting

Forecasting daily store sales up to six weeks ahead, so that Rossmann store managers can plan their staff with more confidence.

Group project, **Time Series & ML Regression: Sales Forecasting**, following **CRISP-DM**.

## From problem to solution

**Company.** Rossmann operates more than 3,000 drug stores in seven European countries.

**Problem.** Store managers have to predict their own daily sales up to six weeks in advance. Each manager works from their own circumstances, so the accuracy varies widely. Staff schedules depend on these forecasts.

**Planned solution.** One machine learning model that forecasts daily sales for 1,115 stores in Germany, using past sales, promotions, holidays and store details.

**Proof.** We will compare the model with simple forecasting rules on past data it has not seen.

The company and its problem are real and described on the [competition page](https://www.kaggle.com/competitions/rossmann-store-sales/overview). We are not working with Rossmann, so our result will be a test on past data, not a live rollout.

## Progress

| CRISP-DM phase | Step from problem to solution | Status |
|---|---|---|
| 1. Business Understanding | Define the problem | [Done](notebooks/01_business_understanding.ipynb) |
| 2. Data Understanding | Find the causes | [Done](notebooks/02_data_understanding.ipynb) |
| 3. Data Preparation | Build a reliable basis | [Done](notebooks/03_data_preparation.ipynb) |
| 4. Modeling | Develop the solution | [Done](notebooks/04_modeling.ipynb) |
| 5. Evaluation | Prove that it works | [Done](notebooks/05_evaluation.ipynb) |
| 6. Deployment | Put it to use | [Done](notebooks/06_deployment.ipynb) |

## Setup

Python 3.10 or newer. On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter lab
```

## Data

The data is **not** in this repository, because the [competition rules](https://www.kaggle.com/competitions/rossmann-store-sales/rules) forbid passing it on.

1. Sign in to Kaggle, then read and accept the rules.
2. Download the files from the [data page](https://www.kaggle.com/competitions/rossmann-store-sales/data).
3. Extract `train.csv`, `test.csv`, `store.csv` and `sample_submission.csv` into `data/raw/`.

Git ignores everything in `data/`.

## Structure

```
data/raw/        original CSV files (local only)
data/processed/  prepared files (local only)
notebooks/       one notebook per CRISP-DM phase
config/          settings of the chosen solution, frozen in phase 4
```

## Working together

1. Start from an up-to-date `main` and create a branch, e.g. `01-business-understanding`.
2. Open a pull request and have one teammate review it before merging.
3. Only one person edits a notebook at a time, because notebook merge conflicts are hard to fix.
4. Before committing a notebook, run **Restart Kernel and Run All Cells**. Keep charts, but do not print large tables of raw data.
