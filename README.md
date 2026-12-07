# ML-Loan-Default-Prediction
# Loan Default Prediction

Predicts the probability that a loan applicant will default (a "bad" loan).

## Files
- loan.ipynb: full analysis and model
- german_credit_data.csv: dataset
- Loan Default Prediction Report.pdf: written report

## Dataset
German Credit data (german_credit_data.csv), from Kaggle:
Kaggle, German Credit Risk

It has 1,000 rows, 21 columns and no missing values. The target is kredit (1 = good loan, 0 = bad loan): 700 good and 300 bad. Column names are in German. 17 predictors are category codes (one-hot encoded) and 3 are numeric (laufzeit, hoehe, alter).

## Requirements
- Python 3.14.0
- pandas 3.0.6
- scikit-learn 1.9.1
- numpy 2.5.3
- matplotlib 3.11.2
- ipykernel

## How to run
1. pip install pandas scikit-learn numpy matplotlib ipykernel
2. Keep loan.ipynb and german_credit_data.csv in the same folder.
3. Open loan.ipynb and click Run All.

## Random seed
42

## Results (test set, 200 applicants, threshold 0.16)
- Model: logistic regression
- Recall: 0.883
- Precision: 0.387
- F1: 0.538
- ROC-AUC: 0.752
- PR-AUC: 0.591 (baseline 0.300)

Assumption: approving a bad loan costs 5 times as much as rejecting a good one.

## Acknowledgements
- Libraries: pandas, NumPy, matplotlib, scikit-learn.
- AI assistance: Claude helped with code 
