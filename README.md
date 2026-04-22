# 🏦 Loan Eligibility Prediction Tool

A machine learning application that predicts whether a loan applicant 
will be approved or rejected based on their financial profile.

## 🚀 Features
- Predicts loan approval using Logistic Regression
- Analyzes key factors: credit score, income, employment history, and loan amount
- Shows prediction confidence percentage
- Visual data analysis with 4 charts
- Test any applicant instantly with custom inputs

## 🛠️ Technologies Used
- Python
- Scikit-learn (Machine Learning)
- Pandas (Data Processing)
- Matplotlib & Seaborn (Data Visualization)
- Jupyter Notebook

## 📊 How It Works
1. Dataset is loaded with applicant financial data
2. Data is cleaned, scaled and split into training/testing sets
3. Logistic Regression model is trained on the data
4. Model predicts loan approval with confidence score

## 🎯 Key Factors in Prediction
| Factor | Good ✅ | Bad ❌ |
|--------|---------|--------|
| Credit Score | 680+ | Below 600 |
| Income | $40,000+ | Below $25,000 |
| Employment | 3+ years | Less than 2 years |
| Loan Amount | Less than 50% of income | More than income |

## ⚙️ How to Run
1. Clone the repository
2. Install dependencies: `pip install scikit-learn pandas matplotlib seaborn`
3. Open `Untitled15.ipynb` in Jupyter Notebook
4. Run all cells from top to bottom
5. Use `predict_loan()` function to test any applicant

## 💡 Sample Predictions
- ✅ Age 35 | Income $65,000 | Credit 720 | 8 years employed → **APPROVED (85.7%)**
- ❌ Age 22 | Income $18,000 | Credit 510 | 1 year employed → **REJECTED (94.4%)**
