# Customer Churn Prediction 📊🤖

## 📌 Project Overview
Customer churn is a major challenge for subscription-based businesses.  
This project builds an **end-to-end Machine Learning system** to predict whether a customer is likely to leave a telecom service based on their demographics, services used, and billing information.

The goal is not just high accuracy, but **identifying churn customers effectively**, which is more valuable from a business perspective.

---

## 🎯 Problem Statement
Predict whether a customer will **churn (leave the service)** using historical customer data.

- Target Variable: `Churn` (Yes / No)
- Type: Binary Classification Problem

---

## 📂 Dataset
- Dataset: **Telco Customer Churn**
- Source: Kaggle
- Rows: **7,043 customers**
- Features: **21 original features**

Key feature categories:
- Customer information (gender, senior citizen, dependents)
- Services used (internet, streaming, tech support)
- Contract and billing details (contract type, monthly charges)

---

## 🧹 Data Preprocessing
The following data cleaning and preprocessing steps were performed:

- Checked for missing values
- Converted `TotalCharges` from object to numeric
- Handled implicit missing values by replacing with 0
- Dropped non-informative identifier (`customerID`)
- Encoded categorical variables using **One-Hot Encoding**
- Converted target variable:
  - Yes → 1
  - No → 0

Final dataset shape after preprocessing:
(7043, 31)

---

## 🧠 Machine Learning Models

### 1️⃣ Logistic Regression (Baseline)
- Accuracy: **~82%**
- Performed well for non-churn customers
- Lower recall for churn customers due to class imbalance

### 2️⃣ Logistic Regression (Class-Weighted)
To handle class imbalance, a **balanced Logistic Regression** model was trained.

- Accuracy: **~75%**
- **Churn Recall improved from 60% → 84%**
- Better suited for business use cases where identifying churners is critical

📌 The balanced model was selected as the final model.

---

## 📊 Model Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score

Special focus was given to **Recall for churn customers**, as missing churners leads to revenue loss.

---

## 💾 Model Saving
The trained model was saved using `joblib` for future deployment:
models/churn_model.pkl

---

## 🛠 Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- Jupyter Notebook
- Joblib
- Git & GitHub

---

## 🚀 Future Improvements
- Feature scaling for faster convergence
- Try advanced models (Random Forest, XGBoost)
- Hyperparameter tuning
- Deploy as a web app using Streamlit
- Add real-time prediction interface

---

## 📌 Key Learnings
- End-to-end ML workflow
- Real-world data cleaning challenges
- Handling class imbalance
- Model evaluation with business perspective
- Version control using GitHub

---

## 👤 Author
**Ishita Singh**

If you found this project helpful, feel free to ⭐ the repository!

