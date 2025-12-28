# 🏦 Credit Card Fraud Detection

## 📌 Overview
This project applies **Logistic Regression** to detect fraudulent credit card transactions using the Kaggle `creditcard.csv` dataset. Fraud detection is challenging due to class imbalance, so undersampling is used to balance legitimate and fraudulent transactions.

---

## ⚙️ Workflow
- **Data Exploration**: Inspect dataset structure, missing values, and class distribution.  
- **Data Preparation**: Separate legitimate vs. fraud, undersample legitimate transactions, and combine into a balanced dataset.  
- **Model Training**: Train a Logistic Regression classifier on the balanced dataset.  
- **Evaluation**: Measure accuracy on training and test sets.  

---

## 📊 Results
- Achieved high accuracy on both training and test sets.  
- Demonstrates the importance of resampling techniques in imbalanced classification problems.  

---

## 🚀 Future Improvements
- Use **SMOTE** or oversampling instead of undersampling.  
- Evaluate with **Precision, Recall, F1-score, ROC-AUC**.  
- Experiment with advanced models (Random Forest, XGBoost, Neural Networks).  
- Apply **feature scaling** for better performance.  

---

## 🛠️ Tech Stack
- Python  
- NumPy, Pandas  
- Scikit-learn  

---

## 📂 Dataset
Dataset: [Kaggle Credit Card Fraud Detection](https://www.kaggle.com/mlg-ulb/creditcardfraud)  
Contains anonymized transaction features and a binary target (`Class`).

---
