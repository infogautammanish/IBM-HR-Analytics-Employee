# Employee Attrition Prediction

## IBM HR Analytics Employee Attrition & Performance

A machine learning project that analyzes employee attrition patterns and builds classification models to identify employees who may be at higher risk of leaving. The project combines exploratory data analysis, data preprocessing, machine learning, model evaluation, feature importance analysis, and HR-focused business recommendations.

## Project Overview

Employee attrition can create significant recruitment, replacement, and productivity costs for organizations. This project uses the IBM HR Analytics Employee Attrition dataset to understand the factors associated with employee turnover and develop a predictive model.

### Dataset

- **Rows:** 1,470 employees
- **Original columns:** 35
- **Target variable:** `Attrition`
- **Employees who stayed:** 1,233
- **Employees who left:** 237
- **Overall attrition rate:** 16.12%

The dataset contains employee demographics, compensation, job information, satisfaction measures, work-life balance, tenure, and other workplace-related attributes.

## Objectives

- Explore employee attrition patterns
- Clean and preprocess the HR dataset
- Analyze attrition across departments and job roles
- Investigate relationships between attrition, income, work-life balance, and tenure
- Train and compare multiple classification models
- Evaluate models using Precision, Recall, F1-Score, and ROC-AUC
- Identify important features associated with attrition
- Translate analytical findings into practical HR recommendations

## Tech Stack

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Scikit-learn**
- **Jupyter Notebook**

## Project Workflow

```text
Data Loading
     ↓
Data Exploration
     ↓
Data Cleaning
     ↓
Feature Encoding
     ↓
Feature Scaling
     ↓
Exploratory Data Analysis
     ↓
Train/Test Split
     ↓
Model Training
     ↓
Model Evaluation
     ↓
Feature Importance
     ↓
HR Insights & Recommendations
```

## Data Preprocessing

The following preprocessing steps were performed:

1. Loaded the HR dataset using Pandas.
2. Checked the dataset shape and structure.
3. Checked for missing values. No missing values were found.
4. Removed columns considered irrelevant to prediction:
   - `EmployeeNumber`
   - `Over18`
   - `StandardHours`
   - `EmployeeCount`
5. Converted the target variable:
   - `Yes` → `1`
   - `No` → `0`
6. Applied one-hot encoding to categorical variables.
7. Standardized features using `StandardScaler`.
8. Used a stratified 80/20 train-test split.

After preprocessing, the dataset contained **44 predictive features**.

## Exploratory Data Analysis

### Attrition by Department

| Department | Attrition Rate |
|---|---:|
| Sales | 20.6% |
| Human Resources | 19.1% |
| Research & Development | 13.8% |

Sales has the highest overall attrition rate.

### Attrition by Job Role

| Job Role | Attrition Rate |
|---|---:|
| Sales Representative | 39.8% |
| Laboratory Technician | 23.9% |
| Human Resources | 23.1% |
| Sales Executive | 17.5% |
| Research Scientist | 16.1% |
| Manufacturing Director | 6.9% |
| Healthcare Representative | 6.9% |
| Manager | 4.9% |
| Research Director | 2.5% |

Sales Representatives show the highest attrition rate among the listed roles.

### Work-Life Balance

| Rating | Attrition Rate |
|---|---:|
| 1 - Poor | 31.2% |
| 2 - Fair | 16.9% |
| 3 - Good | 14.2% |
| 4 - Excellent | 17.6% |

Employees reporting poor work-life balance show substantially higher attrition.

### Tenure

The analysis indicates that attrition is particularly high during the early years of employment, with the project identifying the **1-year mark as a critical retention point**. Attrition becomes lower among employees with longer tenure.

## Machine Learning Models

Three classification algorithms were trained:

1. Logistic Regression
2. Random Forest
3. Gradient Boosting

Because the target variable is imbalanced, `class_weight='balanced'` was used for Logistic Regression and Random Forest.

## Model Performance

| Model | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|
| **Logistic Regression** | 0.341 | **0.617** | **0.439** | **0.799** |
| Gradient Boosting | **0.588** | 0.213 | 0.313 | 0.794 |
| Random Forest | 0.375 | 0.064 | 0.109 | 0.752 |

### Best Model

**Logistic Regression** was selected as the best-performing model based on F1-Score.

- **F1-Score:** 0.4394
- **ROC-AUC:** 0.7986
- **Recall for employees who left:** 0.62

For an attrition use case, recall is especially relevant because failing to identify an employee who may leave can be costly for HR.

## Important Features

The top features identified by the Logistic Regression model's absolute coefficients were:

1. `JobRole_Laboratory Technician`
2. `OverTime_Yes`
3. `BusinessTravel_Travel_Frequently`
4. `JobLevel`
5. `TotalWorkingYears`
6. `JobRole_Sales Representative`
7. `BusinessTravel_Travel_Rarely`
8. `EducationField_Life Sciences`
9. `YearsSinceLastPromotion`
10. `Department_Sales`

These are model-associated features, not proof of direct causation.

## Key Business Insights

### 1. Sales Requires Attention

Sales has the highest department-level attrition at **20.6%**, while Sales Representatives have an attrition rate of approximately **39.8%**.

### 2. Early Tenure Is a Critical Period

The analysis identifies approximately **1 year of tenure** as a major attrition risk point, suggesting that early-career retention initiatives may be valuable.

### 3. Compensation Is Associated With Attrition

Employees who left had a lower median monthly income than employees who stayed in the analyzed dataset.

- Employees who left: approximately **$4,500 median monthly income**
- Employees who stayed: approximately **$6,500 median monthly income**

However, salary alone does not explain attrition.

### 4. Work-Life Balance Matters

Poor work-life balance is associated with substantially higher attrition in the dataset.

### 5. Attrition Is Multi-Factor

The project indicates that employee attrition is associated with a combination of compensation, job role, work environment, tenure, and career progression factors.

## HR Recommendations

### Targeted Compensation Review

- Review compensation for high-attrition Sales roles.
- Focus on Sales Representatives and Sales Executives.
- Consider market benchmarking and performance-based compensation.

### Improved Onboarding and Career Development

- Strengthen onboarding during the first 12-18 months.
- Provide clear career progression paths.
- Introduce mentorship programs.
- Conduct stay interviews around 6, 12, and 18 months.

## Visualizations

The project generates charts for:

- Attrition rate by department
- Attrition rate by job role
- Monthly income distribution by attrition status
- Attrition by work-life balance
- Attrition by years at company
- Confusion matrix
- Top feature importance
- ROC curve comparison

Generated charts are stored in the `charts/` directory.

## Project Structure

```text
IBM-HR-Analytics-Employee-Attrition/
│
├── WA_Fn-UseC_-HR-Employee-Attrition.csv
├── employee_attrition_prediction.ipynb
├── README.md
│
└── charts/
    ├── chart1_dept_attrition.png
    ├── chart2_role_attrition.png
    ├── chart3_income_boxplot.png
    ├── chart4_wlb_attrition.png
    ├── chart5_years_attrition.png
    ├── chart3_confusion_matrix.png
    ├── chart4_feature_importance.png
    └── chart5_roc_curves.png
```

> Rename the notebook and dataset files above if your actual repository filenames are different.

## How to Run

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd IBM-HR-Analytics-Employee-Attrition
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and run the cells from top to bottom.

## Model Limitations

- The analysis is based on historical data from a single organization.
- External factors such as labor-market conditions and competitor offers are not included.
- Employee circumstances that are not represented in the dataset are not captured.
- The model identifies statistical patterns and potential risk, not definitive reasons for leaving.
- Correlation should not be interpreted as causation.
- Employee behavior can change over time, so periodic model validation and retraining may be required.

## Conclusion

This project demonstrates an end-to-end machine learning workflow for employee attrition analysis, from data cleaning and exploratory analysis through predictive modeling and business interpretation.

The analysis highlights **Sales, early tenure, work-life balance, compensation, job role, and career progression** as important areas for HR attention. Logistic Regression achieved the strongest F1-Score among the tested models and provided interpretable feature associations that can support data-driven employee retention strategies.

## Author

**Manish Kumar**

Data Analyst | Python | SQL | Power BI | Machine Learning

---

⭐ If you find this project useful, consider giving the repository a star!
