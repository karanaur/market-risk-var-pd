# market-risk-var-pd
Market risk modeling using Value at Risk (VaR) and stress-conditioned probability of default with public financial data.
# Market Risk Modeling with VaR and Stress-Conditioned PD
## Overview

This project implements a market risk framework using Value at Risk (VaR) to estimate potential losses under normal market conditions, and a stress-conditioned Probability of Default (PD) model to analyze how default risk increases during periods of market stress.

The goal is to demonstrate how market volatility, tail risk, and stress regimes impact both portfolio losses and credit deterioration using publicly available financial data.
## Risk Definitions

**Market Risk**  
The risk of financial loss resulting from adverse movements in market prices over a defined time horizon.

**Value at Risk (VaR)**  
An estimate of the maximum expected loss over a specified time horizon at a given confidence level under normal market conditions.

**Stress-Conditioned Probability of Default (PD)**  
The conditional probability of default given adverse market conditions, proxied through market stress indicators such as volatility spikes and large negative returns.
## Data Sources

- Equity market data: Daily adjusted closing prices for broad market indices
- Volatility indicators: Market-implied volatility indices
- Macroeconomic and stress indicators derived from market returns and volatility regimes

All data used in this project is publicly available and intended for educational and demonstrative purposes.
## Methodology

1. Compute daily log returns from market price data
2. Estimate market risk using:
   - Historical VaR
   - Parametric (Gaussian) VaR
   - GARCH-based VaR with time-varying volatility
3. Backtest VaR models by analyzing exceedances during normal and stressed periods
4. Define market stress regimes using volatility and return thresholds
5. Model Probability of Default as a function of market stress indicators using logistic regression


## Repository Structure

market-risk-var-pd/
│
├── data/
│   ├── market/
│   ├── macro/
│
├── notebooks/
│   ├── 01_returns_and_exploration.ipynb
│   ├── 02_historical_and_parametric_var.ipynb
│   ├── 03_garch_var_model.ipynb
│   ├── 04_var_backtesting.ipynb
│   ├── 05_market_stress_pd_model.ipynb
│
├── src/
│   ├── var_models.py
│   ├── garch.py
│   ├── pd_model.py
│
├── reports/
│   └── market_risk_summary.pdf
│
├── README.md
└── requirements.txt


## Key Findings

- VaR estimates based on normality assumptions tend to underestimate tail risk during periods of market stress
- Volatility clustering significantly increases short-horizon risk estimates
- Probability of Default increases materially during high-volatility and negative return regimes

