Blinkit Customer Churn Prediction

This project predicts customer churn for Blinkit using machine learning.
It was developed in Google Colab as part of a data science project.

📊 Project Workflow

Data Exploration & Visualization

Data Preprocessing & Feature Engineering

Model Training (Logistic Regression, Random Forest, XGBoost)

Model Evaluation (Accuracy, Precision, Recall, F1-score, ROC-AUC)

Feature Importance & Business Insights

🛠️ Tech Stack

Python (Google Colab)

Pandas, NumPy

Seaborn, Matplotlib, Plotly

Scikit-learn, XGBoost

📈 Results
Model Performance
Model	Accuracy	Precision	Recall	F1-Score	ROC-AUC
Logistic Regression	0.924	0.778	0.163	0.269	0.856
Random Forest	1.000	1.000	1.000	1.000	1.000
XGBoost	1.000	1.000	1.000	1.000	1.000

⚠️ Random Forest and XGBoost achieved perfect scores, which indicates possible overfitting.
Future work should include cross-validation and hyperparameter tuning for more generalizable results.

🔍 Feature Importance

From Random Forest and XGBoost, the most important churn drivers are:

LastMonthOrders 🥇

TenureMonths 🥈

SatisfactionScore 🥉

💡 Business Insights

Customers with low recent activity, short tenure, or low satisfaction are most likely to churn.

Retention efforts should focus on:

Offering rewards/discounts to inactive users

Building loyalty programs for new customers

Improving customer satisfaction scores

🚀 How to Run

Clone this repo

Open the notebook in Google Colab

Install dependencies (if running locally):

pip install -r requirements.txt