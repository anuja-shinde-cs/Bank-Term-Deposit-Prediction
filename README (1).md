# Bank Term Deposit Prediction

## Problem Statement
A bank calls customers to offer term deposits, but many of them say no. This project predicts whether a customer will subscribe to a term deposit (yes or no).

## Dataset
- File: `bank.csv`
- 11,162 rows and 17 columns
- Target column: `deposit`

## Steps
1. Load and check the data
2. Explore the data with charts
3. Prepare the data (`duration` is removed to avoid data leakage)
4. Train Logistic Regression and Decision Tree models
5. Evaluate the models and find important features

## Results

| Model | Accuracy | Precision | Recall |
|---|---|---|---|
| Logistic Regression | 69.5% | 73.2% | 56.1% |
| Decision Tree | 68.4% | 71.3% | 55.9% |

## Key Findings
- Students (74.7%) and retired people (66.3%) subscribed more often than other job groups.
- Customers without a housing loan subscribed more often (57% vs 36.6%).
- 91.3% of customers with a successful previous campaign subscribed again.

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook bank_deposit_prediction.ipynb
```

## Tools Used
Python, Pandas, Matplotlib, Scikit-learn, Jupyter Notebook

## Future Work
- Try Random Forest and XGBoost
- Tune the models to improve recall
