# 💳 CreditWise Loan Approval System

An end-to-end Machine Learning pipeline designed to automate and optimize loan approval decisions for financial institutions. This system predicts whether a loan application should be Approved (1) or Rejected (0) using historical applicant data.

---

## 📌 Problem Statement

A mid-sized financial company, SecureTrust Bank, processes hundreds of loan applications daily. The existing manual verification system is:

- Time-consuming  
- Biased and inconsistent  
- Prone to errors  

### Key Challenges:
1. Good customers get rejected → Loss of business  
2. High-risk customers get approved → Financial losses  

To address this, the goal is to build an intelligent loan approval system that:
- Automates decision-making  
- Reduces bias  
- Improves accuracy and efficiency  

---

## 🎯 Objective

Develop a Supervised Machine Learning model that:
- Learns patterns from historical loan data  
- Predicts loan approval status  
- Assists human decision-making with fast and reliable outputs  

---

## 🧠 ML Approach

### 1. Data Preprocessing
- Handling missing values  
- Encoding categorical features (One-Hot Encoding)  
- Feature scaling  

### 2. Exploratory Data Analysis (EDA)
- Distribution analysis  
- Correlation insights  
- Risk pattern identification  

### 3. Feature Engineering
- Debt-to-Income insights  
- Financial behavior indicators  
- Categorical transformations  

### 4. Models Used
- K-Nearest Neighbors (KNN)  
- Logistic Regression  
- Naive Bayes  

### 5. Model Evaluation
- Precision  
- Recall  
- F1 Score  

---

## 📊 Dataset Description

Each row represents a loan applicant with financial and personal attributes:

- Applicant_ID  
- Applicant_Income  
- Coapplicant_Income  
- Employment_Status  
- Age  
- Marital_Status  
- Dependents  
- Credit_Score  
- Existing_Loans  
- DTI_Ratio  
- Savings  
- Collateral_Value  
- Loan_Amount  
- Loan_Term  
- Loan_Purpose  
- Property_Area  
- Education_Level  
- Gender  
- Employer_Category  
- Loan_Approved (Target)  

---

## ⚙️ Pipeline Workflow

Data Collection → Data Cleaning → EDA → Feature Engineering → Model Training → Model Evaluation → Prediction

---

## 🚀 Key Features

- End-to-end ML pipeline  
- Multiple model comparison  
- Reduced bias using data-driven decisions  
- Scalable structure  

---

## 📈 Results

- Logistic Regression provided strong baseline performance  
- KNN captured local patterns effectively  
- Naive Bayes worked well with probabilistic assumptions  

Final model selection was based on F1 Score and Recall to:
- Reduce risky approvals  
- Improve approval of good customers  

---

## 🛠️ Tech Stack

- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn  

---

## 📌 Future Improvements

- Hyperparameter tuning (GridSearchCV)  
- Advanced models (Random Forest, XGBoost)  
- Deployment using Flask / MERN  
- Real-time dashboard  

---

## 👩‍💻 Author

Shivangi Chaurasia  
Machine Learning & Software Development Enthusiast  

EOF
