# NovaBank Customer Churn Prediction

End to end churn prediction pipeline built in SAS Model Studio, covering data preparation, model exploration, model selection, and deployment for scoring.

## Overview

NovaBank is a retail bank facing customer churn. The goal of this project was to identify customers with a higher likelihood of leaving the bank, using demographic, financial, account, and service related data, so that retention efforts can be targeted rather than applied uniformly across the customer base.

The dataset contains 8,000 customer records with a binary target, `Exited` (1 = churned, 0 = retained), and a churn rate of approximately 20.6%.

## Data Preparation

Exploration identified four issues requiring treatment before modelling:

| Issue | Variable(s) | Treatment | Node |
|---|---|---|---|
| Missing values (15%) | CreditScore, Geography | Median imputation (CreditScore), count imputation (Geography) | Imputation |
| Extreme outliers | Balance, EstimatedSalary | Winsorization at the 2nd/98th percentile | Replacement |
| Right skewness | Age | Log transformation | Transformations |
| High cardinality (100 levels) | ServicePackage | Target based encoding (WOE, event probability, frequency ratio) | Feature Machine |

The prepared dataset (imputed, capped, transformed, and encoded variables) was used as the input for model training.

## Model Exploration

Twelve classification models were trained and compared on the same prepared inputs, spanning five model families:

- Decision Tree (Information Gain Ratio, CHAID)
- Forest
- Gradient Boosting (including LightGBM)
- Support Vector Machine (linear and polynomial kernels)
- Neural Network (single and dual hidden layer)
- Logistic Regression (with and without two factor interactions)

Models were compared on validation KS (Youden), AUC, accuracy, average squared error, and cumulative lift.

## Champion Model

**Logistic Regression** was selected as the champion model, achieving the strongest validation separation (KS/Youden = 0.0848, AUC = 0.545). It was registered in SAS Model Manager and used to score a held out sample, producing a customer level churn probability (`P_Exited1`) for each record.

## Key Predictors

Surrogate model variable importance identified three main drivers of predicted churn:

1. **ServicePackage** (target event probability encoding) — the strongest predictor; certain service package groups are consistently associated with higher churn risk.
2. **Geography** — churn risk varies by market, with Germany showing the highest predicted probability, followed by Spain, then France.
3. **Tenure** — churn risk is elevated at specific tenure points (for example, around years 2, 8, and 9) rather than increasing or decreasing steadily.

## Limitations

Validation separation is moderate rather than strong (AUC ≈ 0.55). The model is useful for ranking and prioritising customers by relative churn risk, but should be treated as a decision support tool rather than a precise classifier, and combined with business context before acting on any individual prediction.

## Files

- `NovaBank_Churn_DataPrep_Report.pdf` — data exploration and preparation methodology, including SAS Model Studio node configurations
- `NovaBank_Churn_Final_Report.pdf` — model exploration, champion model selection, predictor interpretation, deployment, and business recommendations
- `NovaBank_Churn_Scored_Sample.csv` — sample scored output showing customer level churn probabilities

## Tools

SAS Model Studio, SAS Model Manager
