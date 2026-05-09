# 📡 Telecom Customer Churn Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat-square&logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.x-orange?style=flat-square&logo=scikit-learn)
![XGBoost](https://img.shields.io/badge/XGBoost-Latest-red?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)

---

## 📌 Project Overview

Customer churn is one of the most critical challenges for telecom companies. Losing a customer is far more expensive than retaining one. This project builds an end-to-end **Machine Learning pipeline** to predict whether a telecom customer is likely to churn, enabling businesses to take **proactive retention actions**.

> **Dataset Source:** IBM Sample Data Sets — Telco Customer Churn

---

## 🔄 Project Workflow

```
Data Collection → EDA → Data Preprocessing → Train/Test Split → ML Models → Best Model → Prediction
```

| Step | Description |
|------|-------------|
| 📥 Data Collection | IBM Telco Customer Churn dataset (7,043 customers, 21 features) |
| 🔍 EDA | Distribution analysis, correlation heatmaps, count plots |
| ⚙️ Preprocessing | Null handling, Label Encoding, SMOTE for class imbalance |
| ✂️ Train/Test Split | 80/20 split with stratification |
| 🤖 ML Models | Decision Tree, Random Forest, XGBoost |
| 🏆 Best Model | Random Forest (highest CV accuracy) |
| 📊 Prediction | Predictive system with saved model & encoders |

---

## 📂 Repository Structure

```
telecom-customer-churn-prediction/
│
├── 📓 Customer_Churn_Prediction_Using_ML.ipynb   # Main notebook (EDA + Modeling)
├── 📊 Telco-Customer-Churn.csv                   # Dataset
├── 📋 requirements.txt                            # Python dependencies
├── 🔒 .gitignore                                  # Files to ignore
├── 📄 LICENSE                                     # MIT License
└── 📖 README.md                                   # Project documentation
```

---

## 📊 Dataset Description

The dataset contains **7,043 rows** and **21 columns**, covering:

| Category | Features |
|----------|----------|
| 🧑 Demographics | `gender`, `SeniorCitizen`, `Partner`, `Dependents` |
| 📱 Services | `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies` |
| 💳 Account Info | `tenure`, `Contract`, `PaperlessBilling`, `PaymentMethod`, `MonthlyCharges`, `TotalCharges` |
| 🎯 Target | `Churn` (Yes / No) |

---

## 🔍 Exploratory Data Analysis

Key insights uncovered during EDA:

- **Class Imbalance:** ~26.5% churn rate vs ~73.5% non-churn — handled using **SMOTE**
- **Tenure:** Customers with shorter tenure are significantly more likely to churn
- **Monthly Charges:** Higher monthly charges correlate with higher churn probability
- **Contract Type:** Month-to-month contracts have the highest churn rate
- **Payment Method:** Electronic check users show higher churn tendency

---

## ⚙️ Data Preprocessing

- Dropped `customerID` (non-informative identifier)
- Replaced blank `TotalCharges` values with `0.0` and converted to `float`
- **Label Encoding** applied to all categorical features (encoders saved via `pickle`)
- Applied **SMOTE** on training data to handle class imbalance

---

## 🤖 Models Trained

| Model | Cross-Validation Accuracy |
|-------|--------------------------|
| Decision Tree | ~79% |
| **Random Forest** ✅ | **~95%** |
| XGBoost | ~93% |

> ✅ **Random Forest** was selected as the final model based on highest 5-fold cross-validation accuracy.

---

## 📈 Model Evaluation (Random Forest on Test Set)

| Metric | Score |
|--------|-------|
| Accuracy | ~80% |
| Precision (Churn) | ~63% |
| Recall (Churn) | ~50% |
| F1-Score (Churn) | ~56% |

---

## 🚀 How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/telecom-customer-churn-prediction.git
cd telecom-customer-churn-prediction
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Notebook

Open `Customer_Churn_Prediction_Using_ML.ipynb` in **Jupyter Notebook**, **JupyterLab**, or **Google Colab**.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/telecom-customer-churn-prediction/blob/main/Customer_Churn_Prediction_Using_ML.ipynb)

### 4. Predict on New Data

The notebook includes a ready-to-use **Predictive System**. After training, simply provide customer input data in dictionary format and run the prediction cell.

```python
input_data = {
    'gender': 'Female',
    'SeniorCitizen': 0,
    'Partner': 'Yes',
    'Dependents': 'No',
    'tenure': 1,
    'PhoneService': 'No',
    # ... (other features)
    'MonthlyCharges': 29.85,
    'TotalCharges': 29.85
}
# Output: "Churn" or "No Churn" with probability
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.8+ | Core language |
| Pandas & NumPy | Data manipulation |
| Matplotlib & Seaborn | Data visualization |
| Scikit-learn | ML models & preprocessing |
| XGBoost | Gradient boosting model |
| Imbalanced-learn | SMOTE oversampling |
| Pickle | Model & encoder serialization |

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🙌 Acknowledgements

- Dataset provided by **IBM Sample Data Sets**
- Inspired by real-world telecom customer retention challenges

---

<p align="center">⭐ If you found this project helpful, please consider giving it a star!</p>
