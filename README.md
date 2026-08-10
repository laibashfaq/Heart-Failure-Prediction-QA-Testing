# 🫀 Heart Failure Prediction — SQA Test Documentation

Software Quality Assurance (SQA) documentation for **[Heart-Failure-Prediction-ML](https://github.com/laibashfaq/Heart-Failure-Prediction-ML)**, a machine learning project that predicts heart disease risk from patient medical data using Logistic Regression, Decision Tree, and K-Nearest Neighbors classifiers.

This repository contains a complete test documentation package — Test Plan, Test Cases, and a Bug Report — created by tracing the notebook's actual code cell-by-cell to design realistic, execution-order-accurate test scenarios for a data science pipeline (rather than a UI application).

## 📌 About This Project

As part of building my QA skill set across different types of software (not just UI apps), I performed a full test cycle on this ML notebook:

- Reviewed the notebook cell-by-cell to trace data flow: loading → cleaning → encoding → scaling → feature selection → model training → evaluation
- Designed **20 test cases** covering environment setup, data quality, preprocessing, feature engineering, model training, evaluation, and reproducibility
- Identified **6 real defects**, including **2 Critical** issues that would break the notebook's own stated results

## 🐞 Key Findings

| Severity | Count |
|----------|-------|
| Critical | 2 |
| High     | 1 |
| Medium   | 2 |
| Low      | 1 |

**Highlight bugs:**
- **Data leakage (Critical):** Feature scaling is fit on the *entire* dataset before the train/test split — a classic ML methodology error that can artificially inflate reported accuracy and ROC-AUC scores.
- **Unfitted model evaluation (Critical):** The Logistic Regression model is evaluated without ever being trained, which raises a `NotFittedError` and breaks end-to-end execution — while Decision Tree and KNN correctly follow the fit-then-evaluate order.

## 📂 Contents

| File | Description |
|------|--------------|
| [`Heart_Failure_Prediction_SQA_Portfolio.pdf`](./Heart_Failure_Prediction_SQA_Portfolio.pdf) | Full documentation in PDF (best for quick viewing) |
| [`Heart_Failure_Prediction_SQA_Portfolio.xlsx`](./Heart_Failure_Prediction_SQA_Portfolio.xlsx) | Editable Excel version with 3 sheets: Test Plan, Test Cases, Bug Report |

## 🛠️ Tools & Approach

- **Testing type:** Static code review + logical execution tracing (cell-by-cell) of a Jupyter Notebook
- **Focus areas:** Data validation, preprocessing correctness, ML methodology (data leakage checks), model training/evaluation order, reproducibility
- **Note:** Actual Results are predicted from code tracing, not a live top-to-bottom notebook run — clearly labeled as "(Predicted)" pending runtime verification

## 🔗 Related

- Original project repository: [Heart-Failure-Prediction-ML](https://github.com/laibashfaq/Heart-Failure-Prediction-ML)
- Related QA portfolio: [Meal-Magic-QA-Testing](https://github.com/laibashfaq/Meal-Magic-QA-Testing)

## 👩‍💻 Author

**Laiba Ashfaq**
Computer Science Graduate | Aspiring SQA Engineer
[LinkedIn](https://www.linkedin.com/in/laiba-ashfaq-b1834a273/) · [GitHub](https://github.com/laibashfaq)
