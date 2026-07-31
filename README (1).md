# AI-Based Customer Churn Prediction

## Project Overview

This project analyzes telecom customer data to identify the key factors that drive customer churn. It combines a Machine Learning classification model (built in Python) with an interactive Power BI dashboard to turn raw customer data into actionable retention insights.

The notebooks clean the raw data and build/compare several classification models to predict whether a customer will **churn (Retained/Churned)**, while the Power BI report gives business users a visual, filterable view of churn performance across contract types, tenure, and payment methods.

---

## Project Objectives

- Analyze customer data across demographics, account details, and subscribed services
- Identify the key factors that drive customer churn
- Build and compare Machine Learning models to predict customer churn
- Create an interactive Power BI dashboard for business monitoring
- Generate actionable insights to improve customer retention

---

## Tools and Technologies

### Data Analysis and Machine Learning

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-Learn
- Jupyter Notebook

### Business Intelligence

- Power BI
- DAX Measures
- Power Query
- Slicers and interactive filters

### Version Control

- GitHub

---

## Dataset Features

The dataset (`Churn_csv.csv`, ~7,043 records) contains customer-related information such as:

- Customer ID
- Gender, Senior Citizen, Partner, Dependents
- Tenure (months)
- Phone Service, Multiple Lines
- Internet Service, Online Security, Online Backup, Device Protection, Tech Support
- Streaming TV, Streaming Movies
- Contract Type
- Paperless Billing, Payment Method
- Monthly Charges, Total Charges
- Churn (target: Retained / Churned)

---

## Machine Learning Model

The Machine Learning model was developed to predict customer churn based on demographic, account, and service-related factors.

### Features Used
- Contract Type
- Tenure
- Monthly Charges
- Internet Service
- Payment Method
- Customer Demographics (Gender, Senior Citizen, Partner, Dependents)

### Workflow
- Data Cleaning
- Feature Engineering
- Data Preprocessing
- Model Training
- Model Evaluation
- Prediction and Insights

---

## Power BI Dashboard

The report gives business users a visual, filterable view of churn performance, including:

- **KPI Cards:** Total Customers, Churn Rate, Average Monthly Charges, Average Tenure
- **Churn Distribution** (column/donut chart)
- **Churn by Contract Type** (column chart)
- **Tenure vs. Churn** breakdown
- Slicers for interactive filtering by contract type, payment method, and internet service

---

## Key Business Insights

- Customers on **month-to-month contracts** churn at a noticeably higher rate than those on one- or two-year contracts.
- Customers with **shorter tenure** are more likely to churn, while long-tenured customers show strong retention.
- Payment method and internet service type show a visible relationship with churn likelihood.
- Random Forest outperformed Logistic Regression, Decision Tree, and KNN on cross-validated accuracy, making it the most reliable choice for churn prediction.
- The Power BI dashboard allows business stakeholders to drill into contract-, tenure-, and payment-level performance without needing to touch the underlying data.

---

## Project Structure

```
Customer-Churn-Prediction/
├── project_1.ipynb                 # Data cleaning & preprocessing notebook
├── project-1.ipynb                 # Feature engineering, model training & evaluation
├── Churn_Customer.pbix             # Power BI dashboard
├── customer churn project.csv      # Cleaned dataset (generated output)
├── hii.pkl                         # Final trained model (pickled)
└── README.md
```

---

## Future Improvements

- Address class imbalance using SMOTE or class-weighting
- Add SHAP/feature importance analysis for model explainability
- Deploy the trained model as an API for real-time churn prediction
- Integrate with a live/cloud database instead of a static CSV
- Automate the Power BI refresh with the cleaned dataset pipeline
