# Financial-Models

Financial Modeling & Quantitative Analysis with Python
This repository contains a collection of Python-based solutions for modern financial challenges, ranging from asset pricing to advanced risk management and volatility modeling.

## 🚀 Core Objectives
  * Apply Python to solve complex financial problems.
  * Implement Quantitative Models for decision-making.
  * Automate financial data retrieval via APIs.
  * Interpret empirical results through data visualization and statistical analysis.

## 🛠️ Project Structure

1. Financial Foundations & Pricing
  * TVM Analysis: Implementation of NPV and IRR scripts.
  * Asset Pricing: Modeling stock prices and integrating market data via APIs.
  * Regression Analysis: Statistical modeling of financial variables.

2. Portfolio Management & Simulation
  * Monte Carlo Simulations: Projecting stock price paths and risk scenarios.
  * Portfolio Optimization: Building the Efficient Frontier and calculating the Sharpe Ratio using scipy.optimize.

3. Time Series & Risk Management
  * Econometrics: Stationarity tests, Lag optimization, and Time Series modeling.
  * Volatility Modeling: Implementing ARCH, GARCH, and EGARCH models.
  * Risk Metrics: Estimating Value at Risk (VaR) and Expected Shortfall (ES).

4. Credit Risk in Python
  * Financial Data Preparation and Cleaning
  * Development of Default Probability (DP) Models: Implementation and comparison of Logistic Regression and Gradient Boosted Trees (XGBoost/LightGBM) algorithms to predict the probability of payment default.
  * Advanced Evaluation and Trade-offs: Use of financial sector-specific metrics such as ROC Curves (AUC) and Confusion Matrix to balance accuracy (not rejecting good clients) and rejection (identifying the maximum number of defaulters).
  * Acceptance Strategy and Impact Analysis: Calculation of thresholds based on acceptance quantiles (e.g., 85%) to align technical predictions with the bank's business objectives and measure the bad loan rate.
  * Calibration and Expected Loss: Evaluation of the Calibration Curve to ensure that probabilities are realistic and calculation of Expected Loss (EL) by integrating Probability of Default (PD), Exposure (EAD), and Loss Severity (LGD).

## 🧰 Tech Stack

Language: Python

Data Science: Pandas, NumPy, Matplotlib, Seaborn

Quantitative: Statsmodels, Arch, Scipy
