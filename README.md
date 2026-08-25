# Job-Market-Forecasting
Time series forecasting of weekly Google search interest for three tech job roles ( Data Analyst, Software Engineer, and Cybersecurity Specialist) over a period of five years, using SARIMA models.

## Overview 
The project covers three stages: exploratory analysis and stationarity testing(ADF tests, seasonal decomposition, log/differencing transformations), SARIMA model selection and forecasting on a held-out test period and residual diagnostics to confirm model adequacy.

## Dataset
`tech_roles_trends.csv`- weekly search interest values for three roles, from 2019–2024.

## Key Findings

- All three roles show a clear 52-week seasonal cycle.
- Data Analyst search interest was non-stationary and required log transformation plus first differencing, the other two roles were stationary as-is.
- SARIMA(1,1,1)(1,1,0,52) was the best-fitting model across all three roles.
- Software Engineer had the most accurate 12-week forecast (MAPE ≈7.2%).
- Residual diagnostics confirmed no remaining autocorrelation, though residuals were not perfectly normally distributed.

## Tech Stack

pandas, numpy, matplotlib, scipy, statsmodels, scikit-learn

## Getting Started

```bash
pip install -r requirements.txt
jupyter notebook Job_Market_Forecasting.ipynb
```

