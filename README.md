HR Prediction Task — Employee Attrition Analysis

📚 Project Background
This project was part of the Data Science & Machine Learning curriculum at DECICOMP. 
It was one of the assigned projects given to students to practice data analysis, 
exploratory data visualization, and machine learning model development.

📌 Project Overview
Employee turnover is one of the most expensive challenges for companies.
This project analyzes which factors contribute most to employee attrition and builds a machine learning model that predicts whether an employee is likely to leave.

The goal is to help HR teams make data‑driven decisions to improve retention, satisfaction, and productivity.

📊 Dataset Description

    The dataset contains the following features:

    satisfaction_level — Employee satisfaction score

    last_evaluation — Most recent performance evaluation

    number_project — Number of projects handled

    average_montly_hours — Monthly working hours

    time_spend_company — Years spent in the company

    Work_accident — Whether the employee had a workplace accident

    left — Target variable (0 = stayed, 1 = left)

    promotion_last_5years — Whether the employee was promoted

    dept — Department

    salary — Salary level (low, medium, high)

🎯 Business Questions
    Which factors most strongly influence employee turnover

    Are employees with low satisfaction more likely to leave

    Does working too many hours increase attrition

    How does salary level affect retention

    Which departments have the highest turnover

🔍 Exploratory Data Analysis (EDA)
    The notebook includes:

    Attrition distribution

    Satisfaction vs. attrition

    Monthly hours vs. attrition

    Correlation heatmap

    Department‑wise turnover

    Salary‑wise turnover

🤖 Machine Learning Model
    Models tested:

    Logistic Regression

    Random Forest Classifier

    Decision Tree

    Evaluation metrics:

    Accuracy

    Precision

    Recall

    F1‑Score

    ROC‑AUC

📈 Key Insights
    Employees with low satisfaction are significantly more likely to leave

    High monthly working hours correlate with higher attrition

    Employees with no promotion in 5 years show higher turnover

    Low salary groups have the highest attrition

    Some departments (e.g., sales, support) show higher turnover rates

🏁 Conclusion
    This project demonstrates how HR teams can use data analytics and machine learning to:

    Identify at‑risk employees

    Improve retention strategies

    Optimize workload distribution

    Support data‑driven HR decision‑making

🚀 Next Steps
    Add SHAP explainability

    Build a Streamlit dashboard

    Add SQL analysis

    Deploy the model as an API
    
    FARID AHMAD HAMIDI
