# Results

This page will summarize the empirical findings of the project, based on out-of-sample testing of CME models across different kernel types and data frequencies.

## Structure

The results will be organized as follows:

## 1. Validation Performance (Hyperparameter Tuning)

* Pooled out-of-sample $R^2$ from validation sets
* Best hyperparameters found by Optuna for each kernel and frequency

## 2. Final Out-of-Sample Test Performance

* Equity premium forecasts on unseen test data
* Metrics:

  * Out-of-Sample $R^2$ (Campbell–Thompson)
  * MSE-F statistic (Clark–McCracken)
  * Newey–West corrected OOS t-statistic

## 3. Comparison Across Kernels

* Tables and plots showing how kernel choice affects predictability

## 4. Comparison Across Frequencies

* Monthly vs Quarterly vs Annual forecasting performance

## 5. Benchmark Models (optional)

* Comparison with historical mean forecast
* Possibly linear ridge or OLS

## 6. Robustness Checks (optional)

* Changes in performance when varying lags or predictor sets

---

**Note:** This section will be updated once all test results are finalized and evaluated.
