# Quantitative Finance Fundamentals — Summer Self-Study

A collection of Jupyter Notebooks covering core quantitative finance, risk modeling, statistical analysis, and portfolio theory. Built during the summer break after my second year of university while transferring from **Civil Engineering** to **Financial Engineering (Applied Mathematics & Statistics)**.

## Background & Motivation

Transitioning from civil engineering provided a strong foundation in differential equations, numerical simulation, optimization, and modeling systems under constraints. This repository documents how I applied that analytical toolkit to financial markets—focusing on stochastic asset simulation, statistical validation, tail-risk measurement, and portfolio construction.

## Repository Contents

The notebooks are grouped below by core theme, matching the root directory of this repository:

### 1. Statistics, Distributions & Time Series
- **`distribution_lab.ipynb`** — Explores empirical return distributions, skewness, excess kurtosis, normality tests, and fat-tail behavior compared to Gaussian assumptions.
- **`statistical_interference_&_hypothesis_testing.ipynb`** — Applies confidence intervals, t-tests, p-values, and hypothesis testing frameworks to financial return data.
- **`relationships_learning.ipynb`** — Examines covariance, correlation stability, linear relationships, and cross-asset dependencies.
- **`time-series_analysis.ipynb`** — Covers return transformations, autocorrelation, stationarity checks, and basic time-series modeling.

### 2. Stochastic Simulation & Risk Analytics
- **`Monte_Carlo_Asset_Sim.ipynb`** — Simulates asset price paths using Geometric Brownian Motion (GBM) and analyzes distributional outcomes across scenarios.
- **`VaR_&_ES.ipynb`** — Implements Value-at-Risk (VaR) and Expected Shortfall (CVaR) across historical, parametric, and simulation-based approaches.
- **`drawdown.ipynb`** — Measures peak-to-trough losses, maximum drawdown, drawdown duration, and recovery dynamics.

### 3. Portfolio Theory & Optimization
- **`Portfolio_Risk_&_Diversification.ipynb`** — Quantifies portfolio variance, correlation benefits, and systematic vs. idiosyncratic risk reduction.
- **`Portfolio_optimization_efficient_frontier.ipynb`** — Constructs the Markowitz mean-variance efficient frontier, minimum-variance portfolio, and maximum Sharpe ratio allocation.

### 4. Quantitative Research & Backtesting Workflow
- **`financial_research_workflow.ipynb`** — Structures an end-to-end quantitative research pipeline from data ingestion and cleaning to hypothesis evaluation.
- **`backtesting_fundamental.ipynb`** — Implements core backtesting mechanics, performance attribution, and safeguards against common biases (e.g., look-ahead bias).
- **`mini_quant_research.ipynb`** — Integrates statistical testing, risk metrics, and strategy evaluation into a self-contained mini research study.

## Tech Stack

- **Language:** Python 3
- **Environment:** Jupyter Notebook
- **Core Libraries:** `NumPy`, `Pandas`, `SciPy`, `Statsmodels`, `Matplotlib` *(update if you used `yfinance`, `seaborn`, or `cvxpy`)*

## How to Run Locally

```bash
git clone https://github.com[YOUR-REPO-NAME].git
cd [YOUR-REPO-NAME]
pip install numpy pandas scipy statsmodels matplotlib jupyter
jupyter notebook
```

## Key Takeaways from My Major Transfer

- **From Physical Systems to Stochastic Systems:** Engineering trains you to check boundary conditions, stability, and assumptions—essential habits when modeling noisy financial data.
- **Tail Risk Matters:** Working through `distribution_lab.ipynb`, `VaR_&_ES.ipynb`, and `drawdown.ipynb` reinforced why standard normal assumptions underestimate real market drawdowns.
- **Research Discipline:** Structuring workflows before testing hypotheses prevents overfitting and keeps quantitative analysis reproducible.

## Disclaimer

This repository is strictly for educational and self-study purposes and does not constitute financial or investment advice.
