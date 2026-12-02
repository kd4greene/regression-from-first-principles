# Regression from First Principles: Bias, Variance & Polynomial Model Selection

Three notebooks that build linear regression from the ground up and then answer the question every model raises: **how complex should it be?**

| Notebook | What it shows | Result |
|---|---|---|
| [01 · Salary vs. experience](01_salary_linear_regression.ipynb) | Cleaning, fitting, and evaluating a one-feature model on real salary data | **R² = 0.957**, MAE $4,644 |
| [02 · Regression in theory and practice](02_regression_theory_and_diabetes.ipynb) | Simulated data with known parameters to check that OLS recovers them, then the 10-feature diabetes progression dataset | Train vs. test MSE of 2,869 vs. 2,900 (no overfitting) |
| [03 · Polynomial model selection](03_polynomial_model_selection.ipynb) | Sweeping polynomial degree with held-out evaluation sets, then 1,000-trial simulations of how selection varies | Held-out error bottomed out at **degree 5**; training error kept falling, which is the overfitting signature |

**Takeaway:** training error always rewards complexity, so model choice has to come from held-out data, and even that choice is noisy (notebook 03 measures exactly how noisy).

**Skills:** OLS · residual analysis · train/evaluation splits · bias–variance trade-off · simulation

<sub>Built for Machine Learning Fundamentals (DX603), M.S. in Data Science and Artificial Intelligence, Boston University, Spring 2026.</sub>
