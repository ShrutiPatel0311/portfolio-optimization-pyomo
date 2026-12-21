# Portfolio Optimization with Pyomo and IPOPT

A decision-support model that allocates capital across a portfolio of stocks under business constraints, then maps the risk–return trade-off as an efficient frontier.

Built as a group project for Business Decision Modeling (MS Business Analytics & Project Management, University of Connecticut).

## What it does
- Downloads real price data for 15 U.S. stocks from Yahoo Finance (`yfinance`)
- Calculates monthly returns and the covariance between assets
- Solves a mean–variance portfolio optimization model in **Pyomo** with the **IPOPT** solver
- Plots the efficient frontier and how the optimal allocation shifts as the risk target changes
- Saves the plots and the console log to `output/`

## Tech stack
Python · Pyomo · IPOPT · pandas · NumPy · Matplotlib · seaborn · yfinance

## How to run

```bash
cd portfolio_pipeline
pip install -r requirements.txt
python main.py
```

IPOPT must be installed and on your PATH (for example `conda install -c conda-forge ipopt`). The code also runs in Google Colab.

## Repository structure

```
portfolio_pipeline/
├── main.py                    # entry point
├── src/Portfolio_pipeline.py  # data download, returns, optimization, plots
└── requirements.txt
```
