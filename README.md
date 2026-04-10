Loan Approval Prediction - Exploratory Data Analysis (EDA)
📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a loan approval dataset to understand the key factors influencing loan approval decisions. The goal is to extract meaningful insights, identify patterns, and prepare the dataset for further modeling.

🎯 Objectives
Understand the structure and distribution of the dataset
Identify missing values and handle them appropriately
Analyze relationships between independent variables and loan approval status
Detect outliers and data inconsistencies
Perform feature-level analysis to gain business insights
📂 Dataset Description

The dataset contains customer information used by financial institutions to determine loan eligibility.

Key Features:
Gender – Male/Female
Married – Marital status
Dependents – Number of dependents
Education – Graduate/Not Graduate
Self_Employed – Employment status
ApplicantIncome – Applicant’s income
CoapplicantIncome – Co-applicant’s income
LoanAmount – Loan amount requested
Loan_Amount_Term – Loan repayment duration
Credit_History – Credit record (0/1)
Property_Area – Urban/Semiurban/Rural
Loan_Status – Target variable (Approved/Not Approved)
🔍 EDA Process
1. Data Cleaning
Handled missing values using appropriate techniques (mean, mode, etc.)
Converted categorical variables into proper formats
Removed inconsistencies in data
2. Univariate Analysis
Distribution of numerical features using histograms
Count plots for categorical variables
Identified skewness in income and loan amount
3. Bivariate Analysis
Relationship between features and Loan_Status
Used bar plots and box plots for comparison
Observed impact of:
Credit history on loan approval
Income levels on loan status
Property area trends
4. Multivariate Analysis
Used pair plots and correlation matrix
Identified relationships between multiple variables
📊 Key Insights
Applicants with good credit history have a higher chance of loan approval
Higher income increases approval probability
Loan amount is positively correlated with applicant income
Semi-urban areas show higher loan approval rates
Missing values significantly affect analysis and must be handled carefully

📈 Tools & Technologies Used
Python 🐍
Pandas
NumPy
Matplotlib
Seaborn

🚀 Conclusion
The EDA process helped uncover important patterns and relationships in the dataset. These insights can be used to build a predictive model and improve loan approval decision-making.

📎 Future Work
Build machine learning models for prediction
Feature engineering for better accuracy
Model evaluation and optimization
📌 Author

Sanjana
Aspiring Data Analyst
