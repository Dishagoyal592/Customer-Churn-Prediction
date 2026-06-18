# Customer Churn Prediction & Analytics System

## Project Overview

Customer churn is a major challenge for telecom companies, as retaining existing customers is often more cost-effective than acquiring new ones.

This project aims to analyze customer behavior and predict customer churn using machine learning techniques. The analysis identifies key factors contributing to customer attrition and provides business recommendations to improve customer retention.

---

## Business Problem

Telecom companies lose customers every month due to various reasons such as pricing, contract type, service quality, and customer engagement.

The objective of this project is to:

* Predict whether a customer is likely to churn.
* Identify the major factors influencing churn.
* Generate actionable business insights to support retention strategies.

---

## Dataset

Dataset: IBM Telco Customer Churn Dataset

Dataset Size:

* 7,043 customer records
* 20 original features
* 1 target variable (Churn)

Target Variable:

* Churn = Yes
* Churn = No

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Google Colab

---

## Project Workflow

### 1. Data Cleaning

* Converted TotalCharges to numeric format
* Identified and handled missing values
* Removed irrelevant identifier columns
* Verified data quality and consistency

### 2. Exploratory Data Analysis (EDA)

Performed visual analysis on:

* Customer Churn Distribution
* Contract Type vs Churn
* Monthly Charges vs Churn
* Tenure vs Churn
* Feature Importance Analysis

### 3. Feature Engineering

* Binary encoding for Yes/No variables
* Label encoding for gender
* One-Hot Encoding for categorical variables

### 4. Machine Learning Models

Implemented and evaluated:

1. Logistic Regression
2. Random Forest Classifier

Evaluation Metrics:

* Accuracy
* Precision
* Recall
* F1 Score

---

## Model Performance

### Logistic Regression

* Accuracy: 82.19%
* Precision: 68.71%
* Recall: 60.05%
* F1 Score: 64.09%

### Random Forest

* Accuracy: 79.28%
* Precision: 65.28%
* Recall: 46.38%
* F1 Score: 54.23%

### Best Model

Logistic Regression achieved the best overall performance and was selected as the final churn prediction model.

---

## Key Business Insights

### Customer Churn Rate

* Approximately 26.54% of customers churned.

### Contract Type

* Month-to-month customers showed the highest churn rate (42.71%).
* Two-year contract customers showed the lowest churn rate (2.83%).

### Monthly Charges

* Customers with higher monthly charges were more likely to churn.

### Customer Tenure

* Churned customers had significantly lower tenure than retained customers.

### Important Features

Top factors affecting churn:

1. TotalCharges
2. Tenure
3. MonthlyCharges
4. InternetService_Fiber optic
5. PaymentMethod_Electronic check
6. Contract_Two year

---

## Business Recommendations

* Encourage customers to switch to long-term contracts.
* Implement targeted retention programs for new customers.
* Review pricing strategies for high-risk customer segments.
* Provide loyalty incentives for customers with high churn probability.
* Focus on customers identified as high-risk by the predictive model.

---

## Project Structure

Customer-Churn-Prediction/

├── Customer_Churn_Prediction.ipynb

├── README.md

├── images/

│ ├── churn_distribution.png

│ ├── contract_vs_churn.png

│ ├── monthly_charges_vs_churn.png

│ ├── tenure_vs_churn.png

│ └── feature_importance.png

└── dataset/

```
└── WA_Fn-UseC_-Telco-Customer-Churn.csv
```

---

## Conclusion

This project demonstrates the complete machine learning workflow, including data cleaning, exploratory data analysis, feature engineering, predictive modeling, and business-driven decision making. The final model can help telecom companies proactively identify customers at risk of churn and implement effective retention strategies.
