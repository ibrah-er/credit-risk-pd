# Credit Risk PD Model

## Objective
Develop a Probability of Default (PD) model to assess credit risk and simulate credit approval strategies.

---

## Dataset
German Credit dataset with customer demographic and financial attributes.

- Default rate: ~44%
- Non-default rate: ~56%

---

## Approach
- Converted risk labels into binary default variable (1 = default, 0 = non-default)
- Applied data cleaning and one-hot encoding for categorical variables
- Engineered additional feature: credit per duration
- Standardized features to improve model convergence
- Trained logistic regression model to estimate PD
- Evaluated model performance using ROC-AUC

---

## Model Performance
- ROC-AUC: **0.60**

This indicates moderate predictive power, sufficient for demonstrating credit risk modeling and strategy evaluation.

---

## Credit Strategy Simulation

Evaluated different approval thresholds based on predicted PD:

| Threshold | Approval Rate | Default Rate  |
|-----------|---------------|---------------|
| 0.2       |        9%     |       11%     |
| 0.4       |       40%     |       38%     |
| 0.6       |       71%     |       45%     |

### Key Insight
- Stricter thresholds significantly reduce default rates but sharply decrease approval rates  
- Relaxed thresholds increase approvals but lead to substantially higher risk  

Demonstrates the core trade-off in credit risk management: **growth vs. risk control**

---

## Risk Segmentation

Customers were segmented into risk buckets based on PD:

| Segment       | Default Rate |
|---------------|--------------|
| Low Risk      |       34%    |
| Medium Risk   |       54%    |
| High Risk     |       54%    |

### Key Insight
- Clear separation between low-risk and higher-risk segments  
- Indicates the model captures meaningful risk differentiation  

---

## Business Impact
This project demonstrates how PD models can be used to:

- Support credit approval decisions  
- Optimize approval thresholds based on risk appetite  
- Segment portfolios for risk monitoring and strategy design  

---

## Tools & Technologies
- Python  
- Pandas / NumPy  
- Scikit-learn  
- Matplotlib  

---

## Summary
Built an end-to-end credit risk analysis pipeline including PD modeling, strategy simulation, and portfolio segmentation, reflecting core practices used in retail banking risk analytics.