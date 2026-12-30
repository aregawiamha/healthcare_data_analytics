# 🏥 Hospital Readmission Predictive Model

A data analytics and machine learning portfolio project designed to predict whether a patient will be readmitted to the hospital within **30 days of discharge** (`readmitted_30d`) using patient demographics, clinical history, laboratory results, and hospitalization details [0.1.1].

> **⚠️ Disclaimer:** This project uses a **synthetic dataset** containing no real Protected Health Information (PHI). It is intended strictly for educational and portfolio demonstration purposes and must **not** be used for actual clinical decision-making or patient care [0.1.1].

---

## 📋 Table of Contents
- [Project Overview](#-project-overview)
- [Dataset Overview](#-dataset-overview)
- [Key Exploratory Findings](#-key-exploratory-findings)
- [Methodology & Pipeline](#-methodology--pipeline)
- [Model Performance](#-model-performance)
- [Top Predictive Features](#-top-predictive-features)
- [Tech Stack & Installation](#-tech-stack--installation)
- [Future Improvements](#-future-improvements)

---

## 🎯 Project Overview
30-day hospital readmissions are a critical healthcare quality metric and cost driver. The goal of this project is to build an end-to-end classification workflow—from exploratory data analysis (EDA) and missing-data imputation to leak-free model evaluation—to flag high-risk discharges for targeted follow-up [0.1.1].

**Core Objectives:**
1. Analyze patient demographics, comorbidities, and hospitalization patterns [0.1.1].
2. Engineer domain-relevant risk indicators from clinical and utilization history [0.1.1].
3. Prevent data leakage by splitting train and test sets at the **patient level** (`patient_id`) [0.1.1].
4. Benchmark multiple classifiers using imbalance-aware metrics (ROC AUC, PR AUC, Recall, and F1-Score) [0.1.1].

---

## 📊 Dataset Overview
The dataset (`hospital_readmission_dataset.csv`) contains **10,000 hospital encounters** across **28 columns** [0.1.1].

* **Target Variable (`readmitted_30d`):**
  * `0` (Not Readmitted): **8,501 encounters (85.0%)** [0.1.1]
  * `1` (Readmitted within 30 days): **1,499 encounters (15.0%)** [0.1.1]
* **Feature Categories:**
  * **Identifiers:** `encounter_id`, `patient_id` [0.1.1]
  * **Demographics & Social:** `age`, `sex`, `race`, `insurance`, `social_support`, `distance_to_hospital_miles` [0.1.1]
  * **Hospitalization & Utilization:** `admission_type`, `emergency_admission`, `length_of_stay_days`, `prior_admissions_6mo`, `ed_visits_6mo`, `discharge_disposition`, `discharge_day`, `medication_count`, `followup_scheduled` [0.1.1]
  * **Chronic Conditions:** `chronic_conditions_count`, `diabetes`, `heart_failure`, `copd`, `chronic_kidney_disease`, `cancer` [0.1.1]
  * **Lab Results & Vitals:** `a1c`, `creatinine`, `hemoglobin`, `systolic_bp` [0.1.1]

### Missing Data Summary
Five features contained missing values, which were handled inside the `scikit-learn` preprocessing pipeline [0.1.1]:
| Feature | Missing Count | Missing % | Imputation Strategy |
| :--- | :---: | :---: | :--- |
| `a1c` | 1,808 | 18.08% | Median [0.1.1] |
| `social_support` | 781 | 7.81% | Most Frequent [0.1.1] |
| `creatinine` | 677 | 6.77% | Median [0.1.1] |
| `hemoglobin` | 611 | 6.11% | Median [0.1.1] |
| `distance_to_hospital_miles` | 429 | 4.29% | Median [0.1.1] |

---

## 🔍 Key Exploratory Findings
Descriptive analysis revealed higher 30-day readmission rates among patients diagnosed with chronic conditions compared to those without [0.1.1]:
* **Heart Failure:** **25.3%** readmitted vs. 13.3% without [0.1.1]
* **Chronic Kidney Disease:** **23.1%** readmitted vs. 14.2% without [0.1.1]
* **COPD:** **20.4%** readmitted vs. 14.4% without [0.1.1]
* **Diabetes:** **18.8%** readmitted vs. 13.6% without [0.1.1]
* **Cancer:** **17.6%** readmitted vs. 14.8% without [0.1.1]

---

## 🧠 Methodology & Pipeline

1. **Feature Engineering:**
   * Created age brackets (`age_group`: `18-30`, `31-45`, `46-60`, `61-75`, `76+`) [0.1.1].
   * Engineered binary clinical risk flags:
     * `multiple_chronic_conditions`: `chronic_conditions_count >= 3` [0.1.1]
     * `high_prior_admissions`: `prior_admissions_6mo >= 2` [0.1.1]
     * `long_hospital_stay`: `length_of_stay_days >= 7` [0.1.1]
2. **Leak-Free Train/Test Split:**
   * Used `GroupShuffleSplit` (`test_size=0.20`, `random_state=42`) grouped by `patient_id` so all encounters for a given patient remain exclusively in either the training or test set (2,021 test encounters) [0.1.1].
   * Dropped `encounter_id` and `patient_id` prior to training [0.1.1].
3. **Preprocessing (`ColumnTransformer`):**
   * **Numeric Pipeline:** `SimpleImputer(strategy='median')` $\rightarrow$ `StandardScaler()` [0.1.1]
   * **Categorical Pipeline:** `SimpleImputer(strategy='most_frequent')` $\rightarrow$ `OneHotEncoder(handle_unknown='ignore')` [0.1.1]
4. **Class Imbalance Handling:**
   * Applied `class_weight='balanced'` across all classifiers to account for the 15% positive readmission rate [0.1.1].

---

## 📈 Model Performance
Three classifiers were trained and evaluated on the held-out patient-grouped test set (2,021 encounters) [0.1.1]:

| Model | ROC AUC | Selected By PR AUC |
| :--- | :---: | :---: |
| **Logistic Regression** (`max_iter=1000`, `class_weight='balanced'`) | **0.700** | ✅ **Best Model** [0.1.1] |
| Random Forest (`n_estimators=200`, `max_depth=10`, `class_weight='balanced'`) | 0.689 | — [0.1.1] |
| Decision Tree (`max_depth=6`, `class_weight='balanced'`) | 0.641 | — [0.1.1] |

### Selected Model Breakdown: Logistic Regression
Selected via highest **Average Precision (PR AUC)**, Logistic Regression achieved the following confusion matrix and classification metrics on the test set [0.1.1]:
* **Confusion Matrix:** `1,141` True Negatives | `595` False Positives | `104` False Negatives | `181` True Positives [0.1.1]
* **Recall (Sensitivity):** **63.5%** (captured ~64% of actual 30-day readmissions) [0.1.1]
* **Precision:** **23.3%** [0.1.1]
* **F1-Score:** **34.1%** [0.1.1]
* **Accuracy:** **65.4%** [0.1.1]

---

## 🔑 Top Predictive Features
Feature importance extracted from the fitted **Random Forest** pipeline highlighted the strongest contributors to readmission risk [0.1.1]:
1. `age` (**0.121**) [0.1.1]
2. `distance_to_hospital_miles` (**0.065**) [0.1.1]
3. `creatinine` (**0.063**) [0.1.1]
4. `systolic_bp` (**0.062**) [0.1.1]
5. `hemoglobin` (**0.058**) [0.1.1]
6. `a1c` (**0.057**) [0.1.1]
7. `medication_count` (**0.048**) [0.1.1]
8. `length_of_stay_days` (**0.047**) [0.1.1]
9. `age_group_76+` (**0.039**) [0.1.1]
10. `ed_visits_6mo` (**0.032**) [0.1.1]

---

## ⚙️ Tech Stack & Installation

**Environment & Libraries:**
* Python 3.12 [0.1.1]
* `pandas` (2.1.3) & `numpy` (1.26.2) [0.1.1]
* `scikit-learn` (1.3.2) & `scipy` (1.11.4) [0.1.1]
* `matplotlib` (3.8.2) & `seaborn` (0.13.1) [0.1.1]
* `joblib` (1.3.2) [0.1.1]

**Setup:**
```bash
git clone <your-repo-url>
cd hospital-readmission-prediction
pip install pandas numpy matplotlib seaborn scikit-learn scipy joblib
jupyter notebook

