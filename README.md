# Bank Marketing Prediction System

## 1. Project Overview

An end-to-end Machine Learning project designed to predict whether a bank customer will subscribe to a term deposit following a marketing campaign.

The project covers data preprocessing, model development, evaluation, and threshold optimization.

## 2. Dataset

- Source: UCI Bank Marketing Dataset
- Records: 45,211
- Original features: 17
- Target variable: Customer subscription (Yes/No)

## 3. Machine Learning Models

Two classification algorithms were developed:

- Logistic Regression
- Random Forest Classifier

## 4. Model Evaluation

Both models were evaluated using an independent test set of 9,043 records.

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 88% | 88% |
| ROC-AUC | 0.7720 | 0.8005 |
| Precision (Yes) | 0.48 | 0.47 |
| Recall (Yes) | 0.42 | 0.49 |
| F1-Score (Yes) | 0.45 | 0.48 |

## 5. Feature Importance

Permutation importance identified the following influential features:

1. Month
2. Contact
3. Housing
4. Previous campaign outcome
5. Day

## 6. Key Findings

- Random Forest achieved the highest ROC-AUC.
- Random Forest obtained better recall and F1-score for the positive class.
- Month and contact were the most influential features.
- Machine Learning can support data-driven bank marketing decisions.

## 7. Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## 8. Project Structure

```text
bank-marketing-ml-project/
├── 01_bank_marketing_ml_system.ipynb
├── README.md
└── requirements.txt
```

## 9. Author

Eliseu13

Machine Learning Project | 2026
