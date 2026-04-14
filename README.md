# Employee Attrition Prediction

## Project Overview
This project focuses on predicting employee attrition using machine learning techniques. The goal is to identify employees who are likely to leave the organization and uncover the key factors influencing attrition.

Using the IBM HR Analytics Employee Attrition dataset, the project follows a complete data science workflow including data preprocessing, exploratory data analysis (EDA), model building, and evaluation.

---

## Dataset Information
- **Dataset:** IBM HR Analytics Employee Attrition
- **Total Records:** ~100
- **Target Variable:** Attrition (Yes/No)

### Key Features:
- Age  
- MonthlyIncome  
- JobSatisfaction  
- OverTime  
- WorkLifeBalance  
- TotalWorkingYears  
- YearsAtCompany  
- JobRole  
- EnvironmentSatisfaction  
- MaritalStatus  

---

## Exploratory Data Analysis (EDA)
Performed in-depth EDA to understand patterns and relationships:

- Employees with **lower income** are more likely to leave  
- **Younger employees** show higher attrition rates  
- Poor **work-life balance** leads to higher attrition  
- Low **job satisfaction** strongly correlates with attrition  

Visualizations used:
- Box plots  
- Histograms  
- Scatter plots  
- Correlation heatmaps  

---

## Data Preprocessing
- Handled missing values  
- Encoded categorical variables  
- Feature selection based on correlation analysis  

---

## Machine Learning Models

### 1. Logistic Regression
- Accuracy: 73.9%  
- Precision: 0.35  
- Recall: 0.70  
- F1-score: 0.46  

### 2. Random Forest Classifier
- Accuracy: 84.8%  
- Precision: 0.58  
- Recall: 0.20  
- F1-score: 0.29  

---

## Model Evaluation
Models were evaluated using:
- Accuracy  
- Precision  
- Recall  
- F1-score  

Logistic Regression performed better in identifying employees at risk (higher recall), making it more suitable for attrition prediction.

---

## Key Insights
- Employees with **low job satisfaction, low income, and frequent overtime** are more likely to leave  
- **Younger and less experienced employees** have higher attrition rates  
- Better **work-life balance and environment satisfaction** reduce attrition  

---

## Conclusion
This project demonstrates how machine learning can help organizations proactively identify employee attrition and take preventive actions. Logistic Regression proved to be more effective for this use-case due to its higher recall.

---

## Technologies Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## References
- IBM HR Analytics Employee Attrition Dataset  
  https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset
