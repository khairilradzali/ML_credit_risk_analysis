# Credit Risk Analysis (Day 2 Machine Learning Project)

This project demonstrates a basic end-to-end **credit risk / loan default prediction** pipeline using Python.  
The dataset is simulated to mimic real LendingClub-style credit data, containing borrower financial attributes and a binary loan default label.

---

## 📂 Project Structure

ML_credit_risk_analysis/
│
├── data/ # Simulated dataset (CSV)
├── charts/ # ROC curves, confusion matrices
├── eda_reports/ # HTML/PNG EDA exports
│
├── credit-risk dataset.ipynb # Data simulation notebook
├── EDA.ipynb # Exploratory data analysis
├── modeling_RF_LogisticREg.ipynb # ML modeling
│
└── README.md

yaml
Copy code

---

## 📊 Dataset Description

Simulated columns:

| Column        | Description |
|---------------|-------------|
| **loan_amnt** | Loan amount requested |
| **int_rate**  | Interest rate (%) |
| **annual_inc** | Borrower annual income |
| **dti**       | Debt-to-income ratio |
| **fico_avg**  | Average credit score |
| **purpose**   | Loan purpose (categorical) |
| **term**      | Loan term (36 or 60 months) |
| **emp_length** | Employment length in years |
| **default**   | Target variable (1 = default, 0 = repaid) |

Dataset size: ~6,000 rows.

---

## 🧪 Exploratory Data Analysis (EDA)

Key analyses performed:

- Distribution plots  
- Income vs Default  
- Loan amount vs Interest rate  
- Default heatmap by FICO bucket  
- Correlation matrix  
- Purpose-wise default rates  

All generated outputs are saved in:

eda_reports/

yaml
Copy code

---

## 🤖 Machine Learning Models

Two classification models were trained:

### 1. Logistic Regression
- Baseline model  
- Interpretable  
- Produces probability scores

### 2. Random Forest Classifier
- Non-linear ensemble  
- Captures feature interactions  
- More robust to outliers

---

## 🏁 Model Performance

| Model | AUC | Accuracy |
|-------|-----|----------|
| **Logistic Regression** | ~0.645 | ~0.62 |
| **Random Forest** | ~0.620 | ~0.62 |

ROC curves and confusion matrices are stored in:

charts/

yaml
Copy code

---

## 🚀 Future Improvements

- Feature binning (DTI/FICO buckets)  
- SMOTE oversampling  
- Hyperparameter tuning  
- Add XGBoost / LightGBM  
- Explainability (SHAP)

---

## 📦 Requirements

pandas
numpy
matplotlib
seaborn
scikit-learn

go
Copy code

Install via:

```bash
pip install -r requirements.txt