# Experiments

This page describes the experimental design used to evaluate the performance of RKHS Conditional Mean Embeddings (CME) for equity premium prediction.

## Objective

To test whether nonparametric CME models improve out-of-sample predictability of the equity premium across:

* Different data frequencies (monthly, quarterly, annual)
* Different macro-financial predictor sets
* Different kernel functions

## Datasets

We use macroeconomic and financial predictors at three frequencies:

* **Monthly:** from January 1926 onward
* **Quarterly:** from Q2 1990 onward
* **Annual:** from 1965 onward

Data is cleaned and preprocessed using the `DataCleaner` class:

* Drop variables with >50% missing
* Forward/backward fill missing values
* Apply log transformations to specific variables
* Standardize selected predictors

## Predictor Selection

Predictors are manually selected based on domain knowledge and previous studies. They are set centrally in `config.py`.

Examples:

* Annual: `y`, `eqis`, `ltr`, `corpr`, `infl`, `cay`, `fbm`, `dtoy`, `rdsp`, `gip`, `tchi`
* Quarterly: `y`, `pce`, `crdstd`, `i/k`, `shtint`, `b/m`, `vp`, `dtoy`
* Monthly: `y`, `ygap`, `tbl`, `skvw`, `tail`, `dtoy`, `dtoat`, `lty`

## Kernels Tested

Each experiment fixes the kernel type and runs a full pipeline (train, validate, test). Kernels include:

* RBF
* ARD-RBF
* Laplacian
* Matern ($\nu = 2.5$)
* Polynomial (degree, gamma, coef0)

## Hyperparameter Tuning

CME hyperparameters are selected using `Optuna` to maximize the pooled validation $R^2$:

* $\lambda \in [10^{-4}, 10^1]$
* Kernel-specific parameters:

  * RBF: `length_scale`
  * ARD-RBF: per-dimension `length_scale`
  * Polynomial: `degree`, `gamma`, `coef0`

## Rolling Window Configuration

Each experiment is run on rolling windows defined per frequency (set in `config.py`):

* **Annual:** 30 train, 10 val, 10 test (step 1)
* **Quarterly:** 80 train, 30 val, 10 test (step 5)
* **Monthly:** 800 train, 200 val, 100 test (step 25)

## Workflow

For each frequency:

1. Clean and transform data
2. Select relevant features
3. Create ARX lags (p = 4, q = 1)
4. Split using rolling windows
5. Run `main_train.py` to tune kernel + $\lambda$
6. Run `main_test.py` using the best config on test sets

## Output

Each kernel/frequency combination produces:

* `<kernel>_multivar_train_results.csv`: validation R² and best hyperparameters
* `TEST_<kernel>_multivar_results.csv`: test R², MSE-F, t-statistic

## Experiment Logging

Results are saved automatically in CSV format. All configurations (feature sets, kernel types, window sizes) are controlled via `config.py`, allowing consistent and repeatable experiments.

---

This setup supports fast, modular experimentation with nonparametric CME methods across multiple economic horizons.
