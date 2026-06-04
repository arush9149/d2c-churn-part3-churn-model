# Model Card

## Model Overview

This project predicts customer churn within the next 60 days for a D2C e-commerce business.

The objective is to identify customers at risk of churn and support targeted retention campaigns.

---

## Model Type

Logistic Regression

---

## Target Variable

- churn_next_60d

1 = Customer churns within the next 60 days

0 = Customer remains active

---

## Data Source

rfm_modeling_snapshot.csv

Total Records: 2400

---

## Training Strategy

Provided dataset splits were used:

- Train: 1728
- Validation: 336
- Test: 336

---

## Selected Threshold

0.43

The threshold was selected to improve recall while maintaining strong precision.

---

## Test Performance

- Accuracy: 0.804
- Precision: 0.783
- Recall: 0.839
- F1 Score: 0.810
- ROC-AUC: 0.885

---

## Important Features

Top predictive features include:

- recency_days
- monetary_180d
- return_rate_180d
- negative_ticket_rate_90d
- last_visit_days_ago
- sessions_30d
- frequency_180d

---

## Intended Use

The model is intended to support customer-retention initiatives and proactive outreach campaigns.

---

## Limitations

- Model performance may change as customer behavior evolves.
- Predictions should support, not replace, business decision-making.
- Regular retraining is recommended.