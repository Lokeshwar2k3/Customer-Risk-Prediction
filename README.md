# Customer Risk Prediction

## Project Overview
This project focuses on predicting customer credit risk using Machine Learning techniques. The goal is to identify high-risk customers based on available customer and financial features.

## Machine Learning Models
The following models were implemented and evaluated:

- Random Forest
- XGBoost
- LightGBM

XGBoost was selected as the final model based on its validation performance.

## Project Workflow
1. Data loading and exploration
2. Data cleaning and preprocessing
3. Missing-value handling
4. Feature engineering
5. Categorical encoding
6. Feature scaling and transformation
7. Model training and comparison
8. Model evaluation
9. SHAP-based model explainability
10. Final prediction pipeline validation

## Final Model Performance

**Model:** XGBoost

| Metric | Score |
|---|---:|
| Accuracy | 82.78% |
| Precision | 8.86% |
| Recall | 33.33% |
| F1 Score | 14.00% |
| PR-AUC | 0.0728 |
| ROC-AUC | 0.6767 |

## Explainability
SHAP was used to understand feature importance and explain the model's predictions.

## Repository Contents

- `Bank_GoodCredit_Credit_Risk_Prediction.ipynb` — Complete project notebook.
- `customer_risk_prediction_presentation.pptx` — Project presentation.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- LightGBM
- Matplotlib
- Seaborn
- SHAP
- Jupyter Notebook

## Disclaimer
This project is for educational and demonstration purposes only. Model predictions should not be used as the sole basis for real-world credit decisions.
