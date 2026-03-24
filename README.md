# End-to-End Customer Retention Modeling & Intervention Strategy Using ML & Deep Learning

## Project Overview

Customer churn is a major challenge for banks and subscription-based businesses. Losing existing customers leads to revenue loss and increases the cost of acquiring new customers.

This project builds an **end-to-end machine learning system to predict customer churn and design targeted retention strategies**.

The project not only predicts which customers are likely to leave but also analyzes **why they leave and how businesses can intervene to retain them**.

---

## Problem Statement

Banks need to identify customers who are likely to leave so they can take preventive action.

The objectives of this project are:

- Predict whether a customer will churn
- Identify the key factors driving churn
- Segment high-risk customers
- Estimate the financial impact of retention campaigns

---

## Dataset

The dataset contains customer demographic and financial information used to predict churn.

### Features

- CreditScore – Customer credit score
- Geography – Customer location
- Gender – Male / Female
- Age – Customer age
- Tenure – Years with the bank
- Balance – Account balance
- NumOfProducts – Number of bank products used
- HasCrCard – Whether customer owns a credit card
- IsActiveMember – Activity status
- EstimatedSalary – Estimated annual salary

### Target Variable

**Exited**

- 1 → Customer churned
- 0 → Customer stayed

---

## Project Pipeline

### 1. Data Preprocessing

- Removed unnecessary identifiers
- One-hot encoded categorical variables
- Scaled features using StandardScaler
- Split dataset into training and test sets (80/20)

---

### 2. Baseline Model Comparison

The following machine learning models were trained and compared:

- Logistic Regression
- Random Forest
- XGBoost
- Artificial Neural Network (ANN)

### Model Performance

| Model | Accuracy | ROC-AUC |
|------|------|------|
| Logistic Regression | 0.811 | 0.77 |
| Random Forest | **0.867** | **0.87** |
| XGBoost | 0.848 | 0.85 |
| ANN | 0.856 | 0.864 |

Random Forest achieved the best performance for this structured dataset.

---

### 3. Artificial Neural Network

A deep learning model was built using TensorFlow/Keras.

Architecture:

- Input Layer (11 neurons)
- Hidden Layer (6 neurons, ReLU)
- Hidden Layer (6 neurons, ReLU)
- Output Layer (1 neuron, Sigmoid)

Training Configuration:

- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Batch Size: 10
- Early Stopping used to prevent overfitting

---

### 4. Model Evaluation

Confusion Matrix:
[[1502 93]
[ 195 210]]


Accuracy:
85.6%


ROC-AUC Score:
0.864


---

## Feature Importance Analysis

Random Forest feature importance was used to identify major drivers of churn.

Important factors included:

- Age
- Balance
- Number of Products
- Activity Status
- Geography

Understanding these drivers helps businesses develop targeted retention strategies.

---

## High-Risk Customer Segmentation

Customers with high predicted churn probability were grouped using **K-Means clustering**.

This segmentation allows the business to identify patterns among high-risk customers and create personalized retention campaigns.

Example segments may include:

- Low engagement customers
- High balance but inactive customers
- New customers with low tenure
- Customers using multiple products

---

## Business Impact Simulation

To demonstrate business value, a retention campaign scenario was simulated.

Assumptions:

- High-risk customers identified: 1000
- Retention campaign cost per customer: ₹500
- Average annual revenue per customer: ₹8000

Campaign Cost:
₹500 × 1000 = ₹5,00,000


Potential Revenue Saved:
₹8000 × 1000 = ₹80,00,000


Estimated ROI:
15x return on retention investment


This shows how predictive churn models can significantly improve profitability.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- TensorFlow / Keras
- Matplotlib

---

## Key Insights

- Ensemble tree models performed best on structured tabular data.
- Churn prediction can help businesses proactively retain customers.
- Combining machine learning with business simulations provides stronger real-world value.

---

## Future Improvements

- Hyperparameter tuning
- SHAP explainability
- Model deployment using Flask or FastAPI
- Integration with CRM systems for real-time churn alerts

---

