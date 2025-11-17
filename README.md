# MSCS 634 – Deliverable 2 (Walmart Sales Forecasting)
Author: Safal Poudel
Course: MSCS 634 – Advanced Big Data and Data Mining
Instructor: Prof. Satish Penmatsa

# Regression Modeling and Performance Evaluation

This deliverable builds on the cleaned dataset prepared in Deliverable 1, focusing on developing regression models, performing feature engineering, evaluating predictive performance, and analyzing model behavior.

## 1. Dataset Overview
- Source: Cleaned Walmart dataset from Deliverable 1 (`data/walmart_clean.csv`)
- Target Variable: `weekly_sales`
- Predictors include store metadata, macroeconomic factors, markdown features, and engineered time-based features.

## 2. Feature Engineering
- Extracted `year`, `month`, `weekofyear`
- Created `markdown_total`
- Created `is_big_store` flag
- Dropped raw `date` column
- One-hot encoded categorical features

## 3. Models Implemented
- Linear Regression
- Ridge Regression (α = 1.0)
- Lasso Regression (α = 0.001)

## 4. Model Evaluation Metrics
All models produced identical performance:
- R² ≈ 0.0943
- MSE ≈ 4.7229e+08
- RMSE ≈ 21,732

## 5. Cross-Validation Results
- Mean CV R² ≈ 0.0915 ± 0.0019 for all models
- Very small difference between CV and test R² → stable generalization

## 6. Key Insights
- Regularization (Ridge/Lasso) did not improve performance
- Dataset is noisy → linear models underfit
- Residuals widen as sales increase → heteroskedasticity present

## 7. Challenges
- High sales volatility
- Convergence warnings on Lasso
- Managing large dataset efficiently

## 8. How to Run
```
python -m pip install pandas numpy matplotlib scikit-learn
jupyter notebook Deliverable2.ipynb
```
