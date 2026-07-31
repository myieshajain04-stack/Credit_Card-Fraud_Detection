
# Credit Card Fraud Detection using Logistic Regression

This project aims to detect fraudulent credit card transactions using a logistic regression model. It uses a highly imbalanced real-world dataset with over 280,000 transactions and only 0.17% labeled as fraud.

# 📁 Dataset
The dataset used is the **Credit Card Fraud Detection** dataset made publicly available on [Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud). 
Total Transactions: 284,807  
Fraudulent Cases: 492  
Class Imbalance: ~0.17% fraud  
Features: V1–V28 (anonymized PCA-transformed), Amount, Time, Class

## 🔍 Project Overview

- Preprocessed the dataset using `StandardScaler`  
- Split into training and test sets using `train_test_split`  
- Trained a binary classifier using **Logistic Regression**  
- Evaluated model using:
  - **Accuracy**
  - **Precision**
  - **Recall**
  - **F1-Score**

## ⚙️ Tools & Libraries

- Python  
- Pandas, NumPy  
- scikit-learn  
- Jupyter Notebook

## 📊 Key Results

- **Accuracy on Test Data:** ~99.6%  
- **Class Imbalance Handled:** Evaluation based on multiple metrics, not accuracy alone  
- **Precision:** High  
- **Recall:** Moderate (due to imbalance)

## 📌 Learnings

- Importance of choosing the right evaluation metrics for imbalanced data  
- Challenges of real-world fraud detection  
- Logistic Regression as a baseline model for classification problems

## 💡 Future Improvements

- Apply oversampling (SMOTE) or undersampling techniques  
- Compare with advanced models like Random Forest, XGBoost  
- Add confusion matrix, ROC-AUC score for deeper insight

## 📂 Folder Contents

- `creditcard_fraud_detection.ipynb` – main notebook  
- Dataset not uploaded due to size limits.  
Original dataset available at: [Kaggle - Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- `README.md` – project documentation

---

*This project was independently executed by Simar Juneja as part of self-learning in machine learning.*
