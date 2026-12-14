# Customer Churn Prediction (Telco) — Practice Project

> **Label: Practice project** — public sample dataset, no client. Built as a self-directed learning project with AI-assisted coding.

**Business question:** Which customers of a subscription business are most likely to cancel, and what drives it?

![Churn drivers](out/churn_drivers_eda.png)

## Results (from the notebook)
| Metric | Value |
|---|---|
| Customers / churn rate | 7,043 / 26.5% |
| Best model (chosen by 5-fold CV) | Logistic Regression |
| ROC-AUC — cross-validation / test | 0.846 / 0.842 |
| Recall / precision at 0.5 threshold | 78% / 50% |
| Churners reached by calling the top 20 % risk | 50% (2.5× random) |

**Key insights:** month-to-month contracts churn at 43% vs 3% for two-year contracts; 47% of first-year customers churn. Top model drivers: tenure, InternetService, MonthlyCharges.

![Model evaluation](out/model_evaluation.png)

## What's inside
* `churn_prediction.ipynb` — full workflow: cleaning → EDA → 3 models with cross-validation → test evaluation → drivers → recommendations
* `out/` — charts and `metrics.json`

## Data
*Telco Customer Churn* sample dataset (7,043 customers of a fictional telecom company), from IBM's public GitHub repository `IBM/telco-customer-churn-on-icp4d`.

## Run it
```bash
pip install pandas scikit-learn matplotlib jupyter
jupyter notebook churn_prediction.ipynb
```
