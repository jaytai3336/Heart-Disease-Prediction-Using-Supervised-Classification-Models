# Heart Disease Prediction Using Supervised Classification Models

Comparing four supervised classifiers to predict heart disease presence in patients, evaluated using 5-fold cross-validation with a focus on medical-context metrics (TPR and AUC).

## Project Objective

- Explore and preprocess a heart disease dataset (300 patients, 13 attributes)
- Identify significant predictors of heart disease
- Train and evaluate multiple classification models
- Select the best-performing classifier based on TPR, precision, and AUC

## Dataset Overview

300 patient records with both quantitative and categorical variables. Response variable: `disease` (presence or absence of heart disease).

| Type | Features |
|------|----------|
| Quantitative | `age`, `bp`, `chol`, `heart.rate`, `vessels` |
| Categorical | `sex`, `chest.pain`, `fbs`, `resting.ecg`, `angina`, `blood.disorder` |

Missing values in `blood.disorder` were imputed using the mode.

## Models Applied

Four supervised classifiers implemented and compared using **5-fold cross-validation**:

- Decision Tree
- Naïve Bayes
- Logistic Regression
- K-Nearest Neighbors (KNN)

## Results

| Classifier | TPR | Precision | AUC |
|---|---|---|---|
| Decision Tree | 0.797 | 0.859 | 0.893 |
| Naïve Bayes | 0.804 | 0.841 | 0.912 |
| Logistic Regression | 0.928 | 0.621 | 0.872 |
| **K-Nearest Neighbors** | **0.826** | **0.905** | **0.953** |

**KNN** was selected as the best overall model. TPR was weighted heavily given the medical context — false negatives (missed diagnoses) carry higher risk than false positives.

## Tradeoffs

- KNN is sensitive to feature scaling and irrelevant predictors
- Scales poorly to large datasets compared to parametric models
- Unlike Logistic Regression, offers no direct interpretability of predictor importance

## Repository Contents

- `Heart_Disease_Prediction_Report.docx` — Full written report with analysis and visualisations
- `heart-disease-dsa.csv` — Dataset (300 patients, 13 features)

> Note: The original R Markdown source file was corrupted and is unavailable. The report document contains all analysis outputs and findings.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
