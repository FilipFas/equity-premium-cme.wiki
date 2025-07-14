# Methodology

This page explains the theoretical and computational foundations of the project: **Enhancing Equity Premium Predictability with RKHS Conditional Mean Embeddings**.

## Conditional Mean Embedding (CME)

The Conditional Mean Embedding (CME) is a nonparametric technique to estimate the conditional expectation $\mathbb{E}[Y \mid X = x]$ in a reproducing kernel Hilbert space (RKHS). Instead of modeling $Y \mid X = x$ through a parametric form, CME represents it as a linear operation in a feature space induced by kernels.

Given two random variables $X \in \mathcal{X}$ and $Y \in \mathcal{Y}$, and feature maps $\phi : \mathcal{X} \rightarrow \mathcal{H}_X$, $\psi : \mathcal{Y} \rightarrow \mathcal{H}_Y$, the CME operator $\mu_{Y|x} \in \mathcal{H}_Y$ satisfies:

$$
\mu_{Y|x} = \mathbb{E}[\psi(Y) \mid X = x]
$$

The empirical estimate of the CME operator using a regularized inverse is:

$$
\hat{\mu}_{Y|x} = \Psi (K + \lambda I)^{-1} k_x
$$

where:

* $K \in \mathbb{R}^{n \times n}$: Gram matrix on training data $X$
* $\Psi \in \mathbb{R}^{d \times n}$: matrix of mapped $Y$ values
* $\lambda$: regularization parameter
* $k_x$: kernel vector between test point $x$ and training $X$

## Kernel Methods and RKHS

A kernel $k(x, x')$ defines an implicit mapping of data into a high-dimensional feature space $\mathcal{H}$, where inner products are computed by the kernel:

$$
\langle \phi(x), \phi(x') \rangle = k(x, x')
$$

This allows CME to handle non-linearities in the data without explicitly mapping into $\mathcal{H}$. Several kernels are supported:

* Radial Basis Function (RBF)
* Automatic Relevance Determination (ARD-RBF)
* Laplacian
* Matern ($\nu=2.5$)
* Polynomial

## Feature Engineering

To capture time dynamics, we use an ARX structure:

* Lags of predictors ($p = 4$)
* Lags of the response $y$ ($q = 1$)

This results in a feature space where each sample includes information from the current and previous time steps.

## Rolling Window Splitting

To mimic real-world forecasting and avoid look-ahead bias, we use rolling window evaluation. For each split:

* **Train**: fit CME on a fixed-size training set
* **Validation**: optimize hyperparameters ($\lambda$, kernel params)
* **Test**: evaluate out-of-sample prediction performance

Splits are defined separately for each frequency (monthly, quarterly, annual), and configured in `config.py`.

## Hyperparameter Optimization

We use `Optuna` to search for:

* Regularization $\lambda \in [10^{-4}, 10^1]$
* Kernel-specific parameters (length scale, degree, etc.)

The objective is to **maximize pooled out-of-sample $R^2$** across validation splits.

## Evaluation Metrics

We report the following metrics:

* **Out-of-sample $R^2$** (Campbell–Thompson)
* **MSE-F statistic** (Clark–McCracken)
* **OOS t-statistic** with Newey–West HAC correction

These metrics are computed using predictions from the test set, benchmarked against the rolling mean forecast.

---

This methodology is designed to assess the robustness and generalization of RKHS-CME models in predicting the equity premium across different macro-financial frequencies.
