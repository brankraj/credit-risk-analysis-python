# Credit Risk Analysis & Loan Default Prediction (Kaggle)

End-to-end analysis of a public credit risk dataset, covering data validation, structured preprocessing, exploratory analysis, and predictive modeling to estimate the probability of loan default (`loan_status`).

**Objective:** Predict loan default and identify the key financial drivers of credit risk.

This project demonstrates a complete analytics workflow:

Raw dataset → systematic cleaning → exploratory insight generation → predictive modeling → interpretation of business-relevant drivers.

The final Random Forest model achieved **ROC-AUC 0.93** and **PR-AUC 0.88**, with predictive performance driven primarily by affordability and credit quality variables.

---

## Dataset

- Source: Credit Risk Dataset (Kaggle, by laotse)  
  https://www.kaggle.com/datasets/laotse/credit-risk-dataset  
- ~32,581 loan applications  
- Target variable: `loan_status`  
  - 0 = Non-default  
  - 1 = Default  

The dataset includes demographic, financial, and credit-related variables such as:

- Age  
- Income  
- Employment length  
- Home ownership  
- Loan intent  
- Loan grade  
- Loan amount  
- Interest rate  
- Loan-to-income ratio  
- Historical default flag  
- Credit history length  

*Note: The dataset is not included in this repository and must be downloaded separately from Kaggle.*

---

## Project Workflow

### 1. Data Validation

Before analysis, the dataset was validated for:

- Incorrect data types  
- Missing values  
- Unexpected string formats  
- Outliers and logically inconsistent values  

Several numeric variables were stored as strings with units (e.g., `"22 years"`, `"59000 EUR"`, `"16.02 %"`), requiring systematic parsing before modeling.

---

### 2. Data Cleaning & Preprocessing

Key steps:

- Parsed numeric variables stored as strings:
  - `person_age` → `person_age_yrs`
  - `personal_income` → `personal_income_eur`
  - `loan_int_rate` → `loan_int_rate_perc`
  - `loan_percent_income` → numeric format  

- Removed redundant symbols (years, %, currency)  
- Converted columns to consistent numeric types  
- Replaced clearly invalid outliers (e.g., unrealistic employment length values) with `NaN`  
- Built a **scikit-learn ColumnTransformer pipeline**:
  - Median imputation + scaling for numeric features  
  - Most-frequent imputation + one-hot encoding for categorical features  

This pipeline ensures reproducibility and prevents data leakage.

---

### 3. Exploratory Data Analysis (EDA)

EDA focused on identifying variables most strongly associated with default risk:

- Distribution analysis of numeric variables  
- Default rates across categorical groups  
- Correlation patterns  
- Examination of affordability indicators (loan-to-income burden)  

**Key insight:**  
Affordability and credit quality variables show substantially stronger association with default than basic demographic factors.

---

## 4. Modeling

Two models were trained and evaluated.

---

### Logistic Regression (Baseline Model)

Used as an interpretable baseline to establish initial performance.

**Performance Metrics:**
- ROC-AUC: 0.8712  
- PR-AUC: 0.7202  
- Accuracy: 0.814  

**Default Class (1):**
- Precision: 0.552  
- Recall: 0.779  
- F1-score: 0.646  

The model achieves strong recall (77.9%), identifying most default cases, but with moderate precision, resulting in a higher number of false positives.

![Confusion Matrix — Logistic Regression](images/confusion_matrix_logistic.png)

---

### Random Forest (Final Model)

A non-linear ensemble model capturing complex interactions between financial variables.

**Performance Metrics:**
- ROC-AUC: 0.9323  
- PR-AUC: 0.8842  
- Accuracy: 0.934  

**Default Class (1):**
- Precision: 0.977  
- Recall: 0.715  
- F1-score: 0.826  

The Random Forest model significantly improves discrimination and precision compared to Logistic Regression, indicating that non-linear interactions enhance predictive performance.

![ROC Curve — Random Forest](images/roc_curve.png)

---

## Feature Importance

Permutation importance analysis (Random Forest) identified the strongest drivers of default:

1. Loan-to-income burden (`loan_percent_income`)  
2. Home ownership  
3. Loan grade  
4. Personal income  
5. Loan intent  

![Feature Importance — Random Forest](images/feature_importance.png)

**Key insight:**  
Affordability and credit quality metrics are substantially more predictive of default risk than demographic characteristics.

---

## Business Interpretation

A model of this type could support:

- Risk-based loan approval decisions  
- Pricing strategies aligned with predicted default probability  
- Portfolio risk monitoring  
- Scenario testing (e.g., caps on loan-to-income ratios)  

This project illustrates how structured preprocessing and model interpretation translate raw financial data into actionable risk signals.

---

## Tech Stack

- Python  
- pandas  
- NumPy  
- matplotlib  
- seaborn  
- scikit-learn  

---

## Limitations & Next Steps

- Dataset does not contain real-world data
- Limited hyperparameter tuning  
- Model threshold not optimized for business cost trade-offs  
- Further validation (e.g., cross-validation) could improve robustness

---

## Repository Structure

```text
credit-risk-analysis-python/
│
├── notebook/
│   └── credit_risk_analysis.ipynb
│
├── images/
│   ├── roc_curve.png
│   ├── feature_importance.png
│   ├── confusion_matrix_logistic.png
│
├── requirements.txt
└── README.mdxt
└── README.md


---

## How to Run

1. Downlo: https://www.kaggle.com/datasets/laotse/credit-risk-dataset  d dataset from Kaggle.
2. Place the CSV file in the same directory as the notebook (or update the file path ents.txt


Launch notebook:

jupyter lab



