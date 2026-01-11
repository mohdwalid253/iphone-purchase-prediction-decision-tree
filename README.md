# 📱 iPhone Purchase Prediction using Decision Tree Classifier

## 📑 Table of Contents
- [📌 Project Overview](#project-overview)
- [📂 Dataset Description](#dataset-description)
- [🧠 Problem Type](#problem-type)
- [🛠️ Tech Stack](#tech-stack)
- [🔍 Exploratory Data Analysis](#exploratory-data-analysis)
- [🧹 Data Preprocessing](#data-preprocessing)
- [🌳 Model Building](#model-building)
- [📊 Model Evaluation](#model-evaluation)
- [📈 ROC–AUC Analysis](#roc–auc-analysis)
- [📌 Results & Insights](#results--insights)
- [✅ Conclusion](#conclusion)
- [📂 Repository Structure](#repository-structure)
- [👨‍💻 Authors and Contact](#-authors-and-contact)

---

## 📌 Project Overview
This project predicts whether a customer will purchase an iPhone based on **Gender, Age, and Salary** using a **Decision Tree Classifier**.  
The workflow includes **Exploratory Data Analysis (EDA)**, **feature preprocessing**, **model training**, and **performance evaluation** using classification metrics and ROC–AUC analysis.

---

## 📂 Dataset Description

| Column Name        | Description |
|--------------------|-------------|
| Gender             | Customer gender (Male/Female) |
| Age                | Customer age |
| Salary             | Annual salary |
| Purchase Iphone    | Target variable (0 = No, 1 = Yes) |

---

## 🧠 Problem Type
- Binary Classification  
- Target variable: `Purchase Iphone`

---

## 🛠️ Tech Stack
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- Jupyter Notebook  

---

## 🔍 Exploratory Data Analysis

EDA was conducted to understand:
- Purchase distribution
- Relationship between features and target variable
- Key drivers influencing customer decisions

### 🎯 Purchase Distribution
![Purchase Distribution](images/purchase_distribution.png)

---

### 💰 Salary vs Purchase
![Salary vs Purchase](images/salary_vs_purchase.png)

---

## 🧹 Data Preprocessing
- Label encoding applied to categorical features
- Feature scaling performed for numerical variables
- Dataset split into training and testing sets

---

## 🌳 Model Building
- **Algorithm Used:** Decision Tree Classifier  
- Captures non-linear relationships and decision rules  
- Provides interpretability for customer behavior analysis  

---

## 📊 Model Evaluation

### 🔢 Key Metrics
- **Accuracy:** 82%
- Balanced precision, recall, and F1-score
- Stable performance across both classes

### 📌 Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)

---

## 📈 ROC–AUC Analysis
- **ROC–AUC Score:** 0.81  
- Indicates strong discriminative capability  
- Evaluates model performance across multiple thresholds  

![ROC Curve](images/roc_curve.png)

---

## 📌 Results & Insights
- The model effectively distinguishes buyers from non-buyers
- Salary and Age are the most influential features
- ROC–AUC confirms robustness beyond simple accuracy
- Suitable for customer targeting and decision-support use cases

---

## ✅ Conclusion
The Decision Tree Classifier demonstrates reliable performance in predicting iPhone purchases using demographic and financial features. With an accuracy of 82% and an ROC–AUC score of 0.81, the model shows strong predictive power and interpretability, making it well-suited for practical classification tasks.

---

## 📂 Repository Structure

```
iphone-purchase-prediction/
│
├── 📂 data/
│   └── iphone_purchase_records.csv
│
├── 📂 notebooks/
│   └── iphone_purchase_decision_tree.ipynb
│
├── 📂 reports/
│   ├── iphone_purchase_decision_tree.html
│
├── 📂 images/
│   ├── purchase_distribution.png
│   ├── salary_vs_purchase.png
│   ├── confusion_matrix.png
│   └── roc_curve.png
│
├── 📄 README.md
└── 📄 requirements.txt

```

---

## 👨‍💻 Author & Contact
**Author:** Mohd Walid Ansari  
**Email:** [walidmohd2532001@gmail.com](mailto:walidmohd2532001@gmail.com)  
**GitHub:** [mohdwalid253](https://github.com/mohdwalid253)   
**LinkedIn:** [Mohd Walid Ansari](https://www.linkedin.com/in/mohdwalidansari/)