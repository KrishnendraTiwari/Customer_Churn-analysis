# 📊 Customer Churn Analysis

## 📌 Project Overview

Customer churn is a critical business problem where customers stop using a company’s services. This project performs an **exploratory data analysis (EDA)** on a customer churn dataset to identify patterns, trends, and key factors influencing churn. The insights from this analysis can help businesses improve customer retention strategies.

---

## 📂 Dataset Information

* **Dataset Name:** Customer Churn Dataset
* **Format:** CSV
* **Target Variable:** `Churn` (Yes / No)
* The dataset includes customer demographics, service subscriptions, contract types, payment methods, and tenure information.

---

## 📂 Dataset Source
- Dataset obtained from **Kaggle**
- Dataset Name: *Telco Customer Churn*
- Link: https://www.kaggle.com/blastchar/telco-customer-churn

---

## 🛠️ Tech Stack & Tools

* **Python**
* **VS Code** - Code editor for development and analysis
* **Pandas & NumPy** – Data cleaning and preprocessing
* **Matplotlib & Seaborn** – Data visualization

---

## 🔧 Data Preprocessing

* Converted `SeniorCitizen` from numeric to categorical values (Yes/No).
* Handled missing values in `TotalCharges` by replacing them with 0 for customers with zero tenure.
* Ensured correct data types for numerical and categorical columns.

---

## 📊 Exploratory Data Analysis (EDA)

The analysis focuses on understanding churn behavior through visualizations such as countplots and subplots.

### Key Observations:

* The overall churn rate is approximately **26–27%**.
* Customers with **short tenure (1–2 months)** show significantly higher churn.
* **Month-to-month contract** customers churn more than those with yearly contracts.
* **Senior citizens** have a higher churn rate compared to non-senior customers.

---

## 💡 Service-Based Insights

* Customers **without OnlineSecurity, TechSupport, OnlineBackup, and DeviceProtection** show higher churn.
* **Fiber optic internet** users churn more compared to DSL users.
* Customers with **no internet service** have the lowest churn rate.
* PhoneService and MultipleLines have a relatively smaller impact on churn.

---

## 📈 Visualizations

* Countplots for churn distribution
* Subplots comparing churn across multiple services:

  * PhoneService
  * InternetService
  * OnlineSecurity
  * TechSupport
  * StreamingTV & StreamingMovies

These visualizations help clearly identify high-risk churn segments.

---

## ✅ Conclusion

Customer churn is strongly influenced by service quality, contract duration, and support-related features. Providing better security and technical support services and encouraging long-term contracts can significantly reduce churn.

---
