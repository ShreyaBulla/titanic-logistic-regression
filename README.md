# Titanic Survival Prediction — Logistic Regression

## Overview
Predicting Titanic passenger survival using Logistic Regression with Python and scikit-learn.

## Dataset
- 150 passengers with features: Pclass, Sex, Age, SibSp, Parch, Fare, Embarked
- Target: Survived (0 = No, 1 = Yes)

## Project Steps
1. Data loading and exploration
2. Data preprocessing (missing value imputation, label encoding)
3. Train/test split (80/20)
4. Logistic Regression model training
5. Evaluation metrics and visualizations

## Results
| Metric    | Train  | Test   |
|-----------|--------|--------|
| Accuracy  | 91.67% | 90.00% |
| Precision | 91.89% | 100%   |
| Recall    | 82.93% | 75.00% |
| F1 Score  | 87.18% | 85.71% |
| ROC-AUC   | 89.56% | 87.50% |

## Key Findings
- Sex is the strongest predictor — females had much higher survival rates
- Pclass is strongly negative — 3rd class passengers had lower survival
- Zero false positives on test set (Precision = 100%)

## Libraries Used
- pandas, numpy
- scikit-learn
- matplotlib, seaborn

## How to Run
1. Clone the repository
2. Install dependencies: `pip install pandas numpy scikit-learn matplotlib seaborn`
3. Open `Titanic-style-LogisticRegression.ipynb` in Jupyter Notebook
4. Run all cells
