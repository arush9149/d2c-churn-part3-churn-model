# Error Analysis

## Overview

The final Logistic Regression model achieved strong overall performance, but some customers were still misclassified.

Error analysis helps identify patterns where the model may struggle and highlights opportunities for future improvement.

---

## Example Misclassified Customers

### CUST00044

- Actual: Not Churned
- Predicted: Churned
- Probability: 0.43

Observation:
Customer showed moderate engagement signals and was very close to the decision threshold.

---

### CUST00088

- Actual: Churned
- Predicted: Not Churned
- Probability: 0.39

Observation:
Customer churned despite showing reasonable historical engagement.

---

### CUST00109

- Actual: Not Churned
- Predicted: Churned
- Probability: 0.52

Observation:
Customer exhibited several characteristics associated with churn but ultimately remained active.

---

### CUST00184

- Actual: Churned
- Predicted: Not Churned
- Probability: 0.07

Observation:
Customer churned unexpectedly despite strong behavioral indicators.

---

### CUST00247

- Actual: Churned
- Predicted: Not Churned
- Probability: 0.34

Observation:
Model underestimated churn risk for this customer.

---

### CUST00248

- Actual: Not Churned
- Predicted: Churned
- Probability: 0.51

Observation:
Customer appeared at risk but remained active.

---

### CUST00335

- Actual: Not Churned
- Predicted: Churned
- Probability: 0.79

Observation:
High recency and low activity strongly suggested churn, but the customer remained active.

---

### CUST00379

- Actual: Churned
- Predicted: Not Churned
- Probability: 0.42

Observation:
Customer was near the threshold and difficult to classify correctly.

---

### CUST00437

- Actual: Not Churned
- Predicted: Churned
- Probability: 0.93

Observation:
Customer displayed very strong churn signals but remained active.

---

### CUST00491

- Actual: Not Churned
- Predicted: Churned
- Probability: 0.76

Observation:
Model overestimated churn risk.

---

## Key Findings

Common error patterns include:

- Customers with probabilities close to the selected threshold.
- Customers whose future behavior changed unexpectedly.
- Customers showing mixed engagement and transaction signals.

Future improvements may include additional behavioral features, campaign-response data, and periodic model retraining.