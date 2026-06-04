# D2C Customer Churn Intelligence — Part 3: Churn Prediction Model

## Project Objective

Build a machine learning model that predicts whether a customer will churn within the next 60 days.

---

## Dataset

Source:

- rfm_modeling_snapshot.csv

Records: 2400

Target Variable:

- churn_next_60d

---

## Data Splits

Provided dataset splits were used:

- Train: 1728
- Validation: 336
- Test: 336

---

## Models Evaluated

### 1. Logistic Regression (Baseline)

Validation Results:

- Accuracy: 0.815
- Precision: 0.806
- Recall: 0.762
- F1 Score: 0.783
- ROC-AUC: 0.883

### 2. Random Forest

Validation Results:

- Accuracy: 0.801
- Precision: 0.803
- Recall: 0.721
- F1 Score: 0.760
- ROC-AUC: 0.875

---

## Final Model

Selected Model:

- Logistic Regression

Reason:

Logistic Regression outperformed Random Forest on validation data across Accuracy, Recall, F1 Score, and ROC-AUC.

---

## Threshold Selection

Selected Threshold:

- 0.43

Business Rationale:

A lower threshold improves recall, allowing the business to identify more customers likely to churn and target them with retention campaigns.

---

## Test Performance

- Accuracy: 0.804
- Precision: 0.783
- Recall: 0.839
- F1 Score: 0.810
- ROC-AUC: 0.885

---

## Important Features

Top predictive features:

- recency_days
- monetary_180d
- return_rate_180d
- negative_ticket_rate_90d
- avg_discount_pct_180d
- last_visit_days_ago
- sessions_30d
- frequency_180d

---

## Repository Contents

- churn_model.ipynb
- model.pkl
- metrics.json
- error_analysis.md
- model_card.md
- requirements.txt

---

## Running the Project

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter notebook
```

Open:

```text
churn_model.ipynb
```