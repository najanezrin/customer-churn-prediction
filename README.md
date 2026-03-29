#  Customer Churn Prediction (Lloyds Banking Group Simulation)

##  Overview
This project focuses on predicting customer churn using machine learning techniques. The objective is to identify customers who are likely to leave and provide actionable insights to support retention strategies.

The project follows an end-to-end data science workflow including data analysis, preprocessing, model building, and evaluation.

---

##  Dataset
- **File:** Customer_Churn_Data_Large(Churn_Status).csv  
- **Target Variable:** Churn  
- **Problem Type:** Binary Classification (Churn vs Non-Churn)

---

##  Tech Stack
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  

---

##  Exploratory Data Analysis (EDA)
Key insights:
- The dataset is imbalanced, with fewer churned customers
- Customers with lower tenure are more likely to churn
- Lower engagement and usage patterns indicate higher churn risk
- Service-related features significantly influence churn behavior

---

##  Data Preprocessing
Steps performed:
- Missing values handled using median (numerical) and mode (categorical)
- Outliers treated using IQR-based capping
- Categorical variables encoded using one-hot encoding
- Numerical features scaled using StandardScaler

---

##  Models Implemented

### 1. Logistic Regression
- Used as a baseline model  
- High interpretability  
- Helps understand feature influence  

### 2. Random Forest Classifier
- Captures non-linear relationships  
- More robust and accurate  
- Selected as the final model  

---

##  Model Evaluation
Evaluation metrics used:
- Precision  
- Recall  
- F1 Score  
- ROC-AUC  
- Confusion Matrix  

### Key Results:
- Random Forest achieved higher ROC-AUC and recall
- Logistic Regression provided strong baseline performance
- ROC curve comparison showed better discrimination by Random Forest

---

##  ROC Curve Analysis
ROC curves were used to compare model performance across different thresholds.

- Random Forest showed superior performance with higher AUC
- Better at identifying high-risk customers
- More suitable for business scenarios where recall is critical

---

##  Business Impact
This model can help:
- Identify customers at high risk of churn  
- Enable targeted retention strategies  
- Improve customer lifetime value  
- Support data-driven decision-making  

---

##  Future Improvements
- Implement Gradient Boosting (XGBoost, LightGBM)  
- Apply cost-sensitive learning  
- Perform feature importance analysis  
- Deploy model using an API or dashboard  

---

##  Project Structure
 ├── data/
 │ └── cleaned_customer_churn_data.csv
 ├── notebooks/
 │ └── churn_analysis.ipynb
 ├── README.md

---

## ✅ Conclusion
This project demonstrates a complete machine learning pipeline for customer churn prediction, combining technical analysis with business insights.
