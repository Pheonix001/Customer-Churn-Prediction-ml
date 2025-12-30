# Customer Churn Prediction

## Business Problem
Customer churn directly impacts revenue. This project builds a machine learning model to predict customers likely to churn and identifies the key factors driving churn so that proactive retention strategies can be applied.

## Dataset
IBM Telco Customer Churn Dataset  
7043 customers, 21 original features

## Approach
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Feature engineering and encoding
- Logistic Regression as baseline model
- Random Forest classifier for final model
- SHAP explainability for model interpretation

## Model Performance
The Random Forest model outperformed the Logistic Regression baseline and was evaluated using Precision, Recall, F1-score, and ROC-AUC metrics.

## Key Insights (SHAP)
- Customers with short tenure are significantly more likely to churn
- High monthly charges strongly increase churn risk
- Month-to-month contracts show the highest churn rate
- Contract type and billing behavior are key retention signals

## Business Recommendations
- Encourage customers to move to long-term contracts
- Improve onboarding experience during the first 3 months
- Target high-risk customers with personalized retention offers
- Investigate service quality issues for high-churn segments

## Tools Used
Python, Pandas, NumPy, Scikit-learn, SHAP, Matplotlib, Seaborn

## Outcome
This project demonstrates an end-to-end machine learning workflow with explainable predictions, suitable for real-world deployment and business decision-making.
