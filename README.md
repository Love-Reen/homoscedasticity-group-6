# Homoscedasticity: The Constant-Variance Assumption in Linear Regression

*Group 6 project, Moringa School Data Science.* A teaching notebook that explains what homoscedasticity is, how to spot its violation, and four ways to fix it. It uses a simulated "price of ice cream vs flavour complexity" example throughout.

![Heteroscedastic residuals](images/heteroscedastic_residuals.png)

## What's inside

1. **The five assumptions of linear regression**, focusing on homoscedasticity: residuals should have the same spread at every level of X
2. **Constant error vs growing error:** the same model on two datasets, with residual plots and a **Breusch-Pagan test**
3. **Four fixes, each checked with the same test:**

| Fix | Breusch-Pagan p-value | Result |
|---|---|---|
| None (growing-error data) | 0.0008 | Heteroscedastic |
| Log-transform the target | 0.31 | ✅ Fixed |
| Add the missing variable (premium ingredients) | 0.0015 → 0.95 | ✅ Fixed |
| Weighted least squares (weights = 1/complexity²) | 0.78 | ✅ Fixed |
| Remove outliers (with caution) | — | Residuals evenly spread |

![WLS raw vs weighted residuals](images/wls_weighted_residuals.png)

**Key point:** heteroscedasticity leaves the regression line unbiased but makes its standard errors, p-values and confidence intervals unreliable.

## Run
```bash
pip install numpy pandas matplotlib seaborn scikit-learn statsmodels scipy jupyter
jupyter notebook homoscedasticity_regression_assumptions.ipynb
```

## Contributors
Group 6 · Notebook maintained by **Doreen Wathimu Gitari** ([GitHub](https://github.com/Love-Reen))
