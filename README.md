# Estimating Expected Returns (Mean)

Part of the [Investment Analysis & Portfolio Management](../) series. This project estimates a stock's **expected return** from its historical price series using the sample **mean of periodic returns**, and compares two ways of annualizing that estimate.

## What it does

Using [META] daily price data pulled from Yahoo Finance via `yfinance`, the notebook:

1. Downloads adjusted daily close prices for a given ticker and date range.
2. Computes simple daily returns (`pct_change`).
3. Estimates the expected daily return as the sample mean of those returns.
4. Annualizes the daily estimate two ways:
   - **Compounded (sophisticated):** `(1 + daily_mean) ** 250 - 1`
   - **Crude (linear):** `daily_mean * 250`

Example output for META (2021-01-01 to 2026-08-20):

| Metric | Value |
|---|---|
| Expected daily return | 0.0885% |
| Expected annual return (compounded) | 24.76% |
| Expected annual return (crude) | 22.13% |

[META]: https://finance.yahoo.com/quote/META/

## Project structure

```
src/estimating_expected_returns_mean/
├── __init__.py                              # package entry point (main())
└── estimating_expected_return_mean.ipynb    # analysis notebook
```

## Getting started

This project uses [uv](https://docs.astral.sh/uv/) for dependency management and requires **Python 3.12+**.

```bash
uv sync
```

Then open and run the notebook:

```bash
uv run jupyter notebook src/estimating_expected_returns_mean/estimating_expected_return_mean.ipynb
```

## Key function

```python
def getExpectedReturn(df, price_col_name, annualized=True, annualized_method_sophisticated=True):
    """Returns the expected return of a stock given price data."""
```

- `df` — DataFrame of price data (as returned by `yfinance.download`)
- `price_col_name` — column to compute returns from (e.g. `"Adj Close"`)
- `annualized` — return the annualized figure instead of the daily one
- `annualized_method_sophisticated` — use compounded (`True`) vs. crude/linear (`False`) annualization

## Dependencies

- [pandas](https://pandas.pydata.org/) — data handling
- [yfinance](https://github.com/ranaroussi/yfinance) — market data download
- [matplotlib](https://matplotlib.org/) / [seaborn](https://seaborn.pydata.org/) — plotting
- [ipykernel](https://ipython.readthedocs.io/en/stable/) — Jupyter kernel support

## Notes / caveats

The sample mean of historical returns is a simple, widely-taught estimator of expected return, but it's known to be noisy and sensitive to the sample window — it is not a robust forecast of future performance. This project is for educational purposes as part of a broader portfolio management study, not investment advice.
