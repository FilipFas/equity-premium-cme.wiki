# Getting Started

This guide walks you through installing, running, and understanding the codebase for the project **Enhancing Equity Premium Predictability with RKHS Conditional Mean Embeddings**.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/equity-premium-cme.git
cd equity-premium-cme
```

### 2. Install required Python packages

We recommend using a virtual environment (e.g., `venv` or `conda`).

```bash
pip install -r requirements.txt
```

Python 3.9 or higher is required.

## Project Structure

```
.
├── cme_model.py          # CME model and kernel logic
├── cleaning.py           # Data cleaning, standardization, lagging, splitting
├── main_train.py         # Validation & hyperparameter tuning
├── main_test.py          # Final out-of-sample testing
├── config.py             # Central configuration for features and parameters
├── results/              # Output CSVs for performance
├── data/                 # Input datasets (CSV format)
└── README.md             # Project documentation
```

## How to Run

### Training (Hyperparameter Optimization)

```bash
python main_train.py
```

This will:

* Clean and standardize macro-financial data
* Create autoregressive lags and rolling splits
* Use Optuna to optimize CME hyperparameters for each frequency
* Save validation R² and best parameters to a `*_train_results.csv` file

### Testing (Out-of-Sample Evaluation)

```bash
python main_test.py
```

This will:

* Reload cleaned data
* Apply selected features and lags
* Use the best hyperparameters from training
* Compute OOS R², MSE-F, and HAC t-statistics
* Save results to `TEST_<kernel>_multivar_results.csv`

## Output Files

* `polynomial_multivar_train_results.csv` — validation R² and best params
* `TEST_polynomial_multivar_results.csv` — test performance metrics

## Requirements

* pandas
* numpy
* scikit-learn
* optuna
* statsmodels
* scipy

Install all dependencies using:

```bash
pip install -r requirements.txt
```

## Notes

* All variable selections and window sizes are configured in `config.py`
* You can test different model settings by modifying that single file
