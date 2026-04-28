# Проекти по Методи и алгоритми за предварителна обработка на големи данни

## 1. Customer Churn Prediction

Проект за предсказване дали клиент ще напусне услугата на компанията.

Използван dataset: Telco Customer Churn (Kaggle)

Приложени техники:
- обработка на липсващи стойности
- откриване на крайни стойности
- кодиране на категориални данни
- feature engineering
- стандартизация
- PCA
- SMOTE
- feature selection

Използвани модели:
- Logistic Regression
- Random Forest

Основен извод:
Предварителната обработка значително подобрява откриването на клиенти с риск от напускане.

---

## 2. Credit Card Fraud Detection

Проект за откриване на измамни транзакции с кредитни карти.

Използван dataset: Credit Card Fraud Detection (Kaggle) => https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

Приложени техники:
- премахване на дублирани записи
- откриване на outliers
- Z-score
- стандартизация
- PCA
- Isolation Forest
- DBSCAN

Основен извод:
При fraud detection най-важно е откриването на аномалии, а не само високата accuracy.
