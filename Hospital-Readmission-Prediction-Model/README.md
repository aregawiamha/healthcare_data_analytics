# Hospital Readmission Prediction Model

## Project Overview
This healthcare analytics and machine-learning project explores whether a hospital encounter is followed by a **readmission within 30 days of discharge**. Using patient demographics, medical history, encounter details, laboratory measurements, and discharge-related information, the project develops and compares classification models to identify patterns associated with readmission risk.

**Project type:** Healthcare Analytics | Exploratory Data Analysis | Predictive Machine Learning

> **Data and use disclaimer:** This project uses a synthetic dataset and contains no real patient information. It is intended for educational and portfolio demonstration only. The model is not clinically validated and must not be used to make decisions about patient care.

## Objectives
- Explore patient demographics and hospitalization characteristics.
- Examine patterns and factors associated with 30-day readmission.
- Assess missing data and prepare features for machine learning.
- Train and compare classification models.
- Evaluate model performance and review important predictors.

## Dataset
The notebook analyzes **10,000 hospital encounters** with **28 original columns**. The target variable is `readmitted_30d`:

- `1` — readmitted within 30 days.
- `0` — not readmitted within 30 days.

Features include age, sex, race, insurance, admission type, length of stay, prior admissions and emergency department visits, chronic conditions, discharge disposition, medication count, follow-up scheduling, social support, distance to hospital, and clinical measurements such as A1C, creatinine, hemoglobin, and systolic blood pressure.

The dataset contains 1,499 readmissions (approximately **15.0%**) and 8,501 non-readmissions (approximately **85.0%**).

## Tools and Technologies
- Python
- pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn
- Jupyter Notebook

## Project Workflow
1. Load and inspect the dataset, including data types, duplicates, missing values, and target distribution.
2. Perform exploratory analysis of readmission patterns by age, prior admissions, length of stay, and chronic conditions.
3. Engineer additional indicators for multiple chronic conditions, frequent prior admissions, and longer hospital stays.
4. Split the data into training and test sets by patient using `GroupShuffleSplit`, keeping each patient's encounters together.
5. Build preprocessing pipelines using median imputation and scaling for numeric features, and most-frequent imputation and one-hot encoding for categorical features.
6. Train and compare Logistic Regression, Decision Tree, and Random Forest classifiers.
7. Evaluate models using accuracy, precision, recall, F1 score, ROC AUC, PR AUC, ROC curves, and a confusion matrix.
8. Examine Random Forest feature importance.

## Model Results

| Model | ROC AUC |
|---|---:|
| Logistic Regression | **0.700** |
| Random Forest | 0.689 |
| Decision Tree | 0.641 |

Logistic Regression achieved the highest ROC AUC in the notebook's comparison. It was also selected for the confusion-matrix analysis by the notebook's average-precision-based selection step.

![ROC Curve Comparison of Machine Learning Models](ROC%20Curve.png)

For Logistic Regression, the reported test-set metrics were:

| Metric | Result |
|---|---:|
| Accuracy | 65.4% |
| Precision | 23.3% |
| Recall | 63.5% |
| F1 score | 34.1% |

The model identified approximately 63.5% of actual readmissions, but its precision of 23.3% indicates that many encounters flagged as high risk were not followed by a readmission. These results suggest moderate ability to distinguish readmission risk and a meaningful false-positive trade-off. The notebook output does not provide the numerical PR AUC values, so they are not listed here.

![Confusion Matrix - Logistic Regression](Confusion%20Matrix.png)

## Interpretation of Findings

The descriptive analysis showed higher readmission rates among encounters involving certain chronic conditions:

- Heart failure: **25.3%** with the condition versus 13.3% without.
- Chronic kidney disease: **23.1%** versus 14.2%.
- COPD: **20.4%** versus 14.4%.
- Diabetes: **18.8%** versus 13.6%.
- Cancer: **17.6%** versus 14.8%.

In the Random Forest feature-importance analysis, age was the most important listed feature (0.121), followed by distance to hospital (0.065), creatinine (0.063), systolic blood pressure (0.062), hemoglobin (0.058), and A1C (0.057). Feature importance reflects a feature's contribution to the fitted model; it does not show whether the feature increases or decreases risk and does not establish causation.

Overall, Logistic Regression performed best by ROC AUC, while its precision and recall show that the model's risk predictions would need careful review and further improvement before any practical use.

## Conclusion

This project demonstrates an end-to-end workflow for analyzing synthetic hospital encounter data and predicting 30-day readmission. Logistic Regression achieved the strongest ROC AUC among the three evaluated models (0.700), with 63.5% recall and 23.3% precision. The analysis highlighted age, selected clinical measurements, distance to hospital, prior healthcare use, and chronic conditions as relevant patterns or model predictors.

The results are useful for demonstrating healthcare data analysis and classification techniques, but they are not sufficient for clinical deployment. Future work could include tuning the classification threshold, assessing probability calibration, evaluating performance across patient subgroups, and validating the approach on independent real-world data. Any future clinical application would require rigorous validation and appropriate clinical oversight.


