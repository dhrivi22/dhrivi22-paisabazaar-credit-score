# Paisabazaar Credit Score Analysis and Classification

Exploratory data analysis and machine learning to classify a customer's credit score as **Good**, **Standard** or **Poor**.

## Problem Statement
Paisabazaar helps customers find loans and credit cards, so it needs to judge creditworthiness. This project studies what affects credit scores and builds a model to predict them, to support loan approval and risk management.

> The project is titled "Banking Fraud Analysis", but the data has no fraud label. The work follows the business context: credit score classification.

## Dataset
- 100,000 rows and 28 columns
- 12,500 customers, 8 monthly records each
- No missing values or duplicate rows
- Target: `Credit_Score` (Standard 53%, Poor 29%, Good 18%)

## What the Notebook Covers
1. Data exploration and data dictionary
2. Data wrangling and feature engineering
3. 15 charts (univariate, bivariate, multivariate)
4. 3 hypothesis tests
5. Logistic Regression, Random Forest and Histogram Gradient Boosting, with hyperparameter tuning
6. Feature importance and model saving

The train and test data are split **by customer** (80:20), so the model is tested only on customers it has never seen.

## Key Insights
- Median outstanding debt: about 1,945 (Poor) and 736 (Good)
- Median interest rate: 21 (Poor) and 7 (Good)
- Median payment delay: 27 days (Poor) and 10 days (Good)
- 60% of records with a Bad credit mix have a Poor score

## Results
Final model: **tuned Histogram Gradient Boosting**

| Metric | Score |
|---|---|
| Accuracy | 0.680 |
| Macro F1 | 0.675 |
| ROC AUC | 0.866 |

Most important features: credit mix, interest rate, payment delay and outstanding debt.

## How to Run
1. Open `Paisabazaar_Credit_Score_Project.ipynb` in Google Colab.
2. Upload `dataset-2.csv` in the Files panel.
3. Select **Runtime > Run all**.

## Tools Used
Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, scikit-learn, joblib

## Limitations
- The results show associations, not causes.
- The model relies heavily on `Credit_Mix`, whose origin should be verified.
- The model should support human credit decisions, not replace them.
