Customer Churn Prediction
Overview

This project focuses on predicting customer churn using machine learning techniques. The goal is to identify customers who are likely to leave and provide actionable insights to support retention strategies.

The project follows a complete data science workflow:

Exploratory Data Analysis (EDA)
Data Cleaning & Preprocessing
Model Building & Evaluation
Business Interpretation
Dataset
Dataset: Customer_Churn_Data_Large(Churn_Status).csv
Target Variable: Churn
Type: Binary Classification (Churn vs Non-Churn)
Tech Stack
Python
Pandas, NumPy
Matplotlib
Scikit-learn
Exploratory Data Analysis

Key insights from EDA:

Dataset is imbalanced with fewer churned customers
Customers with lower tenure and engagement show higher churn
Service type and subscription features significantly influence churn
Behavioral features are stronger predictors than demographic features
Data Preprocessing

Steps performed:

Missing values handled using median (numerical) and mode (categorical)
Outliers treated using IQR-based capping
Categorical variables encoded using one-hot encoding
Numerical features scaled using StandardScaler
Models Used
1. Logistic Regression
Baseline model
High interpretability
Useful for understanding feature impact
2. Random Forest Classifier
Captures non-linear relationships
Better performance on complex data
Selected as final model
📊 Model Evaluation

Metrics used:

Precision
Recall
F1 Score
ROC-AUC
Confusion Matrix
Key Results:
Random Forest outperformed Logistic Regression in ROC-AUC and recall
Logistic Regression provided strong interpretability
ROC curve confirmed better discrimination by Random Forest
📈 ROC Curve Comparison

ROC curves were used to compare model performance across different thresholds.

Random Forest achieved higher ROC-AUC
Better at identifying high-risk customers
More suitable for business use where recall is important
Business Impact

This model can help:

Identify customers likely to churn
Enable targeted retention strategies
Improve customer lifetime value
Support data-driven decision making
Future Improvements
Use Gradient Boosting (XGBoost, LightGBM)
Apply cost-sensitive learning
Perform feature importance analysis
Deploy as an API or dashboard
📁 Project Structure
├── data/
│   └── cleaned_customer_churn_data.csv
├── notebooks/
│   └── churn_analysis.ipynb
├── README.md
Conclusion

This project demonstrates a complete machine learning pipeline for churn prediction, combining technical accuracy with business relevance.
