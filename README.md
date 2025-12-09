# FinGuard AI – Task 2 (Fraud Detection)

This repository contains the implementation of **Task 2** for FinGuard AI, focused on training, evaluating, and explaining fraud detection models using the cleaned dataset from Task 1.

## 🔹 Objective
- Train 3 ML models:
  - Random Forest  
  - XGBoost  
  - SVM  
- Handle imbalance using **SMOTE**
- Tune hyperparameters (GridSearchCV)
- Evaluate using:
  - Recall (Fraud class)
  - AUC-ROC
  - Confusion Matrix
  - Classification Report
- Explain best model using **SHAP** (global + local)

## 🔹 Files
fineguardai-task2.ipynb
df_resampled.xlsx


## 🔹 Summary
- **XGBoost** achieved the best AUC and Recall.
- SHAP identified the most important features contributing to fraud detection.
- Positive SHAP → increases fraud probability  
- Negative SHAP → decreases fraud probability  

