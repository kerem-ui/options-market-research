# Options Market Research Platform

A Python research and backtesting platform for testing options and ETF strategies on historical data.

> **Research and backtesting only.** There is no broker connection and no live order execution. `LIVE_TRADING_ENABLED` is hard-coded to `False`. No result here is a trading recommendation.

## Key findings

- **No deployable edge in simple vertical spreads.** Bull call, bear put and bull put spreads were backtested on full-year SPY 2022 options data. Each was profitable only when the market regime matched its directional bias.
- **An apparent edge disappeared when the regime changed.** The bear put spread looked profitable in the H1 2022 bear market (+0.65%, profit factor 2.41), but its expectancy fell from +$64.90 to −$65.00 per trade during the Q4 2022 recovery.
- **Results were sensitive to costs.** Under wider bid-ask assumptions, the bear put spread's H1 return shrank from +0.90% to +0.20%.
- **2022 was mostly a negative volatility-risk-premium year.** ATM implied volatility exceeded 21-day realised volatility on only ~40% of trading days, so naive short-volatility ideas need caution.

Full results: `reports/research/v571_tradability/`.

## Data

| Dataset | Coverage | Rows |
|---|---|---:|
| SPY options (ThetaData EOD + Greeks) | Jan–Dec 2022 | 1,096,626 |
| SPY options (out-of-sample) | Jan 2023 | 75,568 |
| QQQ options | Jan 2022 | 65,388 |
| ETF prices | yfinance (synthetic fallback for offline runs) | – |
| Macro series | FRED: DGS10, DGS2, T10Y2Y, FEDFUNDS, CPIAUCSL, UNRATE | – |
| Company filings | SEC EDGAR | – |

Options data is licensed and is **not included** in this repository.

## Methodology

- **No look-ahead bias:** every order has a decision date strictly before its fill date; fills happen on the next bar.
- **Realistic costs:** bid-ask spread, slippage and per-contract fees are charged on every leg.
- **Defined risk only:** naked short option positions are rejected by the risk layer.
- **Falsification before any edge claim:** cost-sensitivity sweeps, rolling start dates, non-overlapping windows, bear vs recovery regime splits, and expectancy / profit-factor analysis.
- **Options features:** realised volatility, IV rank and percentile, IV–RV spread, put/call skew, term structure, liquidity and cost diagnostics.

## Also in this repository

- ETF strategies: trend following, cross-sectional factor blend and pairs trading (price-only; subject to survivorship bias).
- Macro and event annotation layer (FRED series, CPI / FOMC dates) used to explain trades, not to generate signals.
- SEC EDGAR company research layer.
- Local Streamlit dashboard (read-only).

## Project structure

```
src/quantbot/
  options/      pricing, Greeks, spreads, backtest engine, features
  backtest/     orders, simulated broker, engine, performance
  risk/         risk manager, drawdown, VaR/ES, stress tests
  costs/        transaction costs and slippage
  strategies/   strategy definitions
  macro/  research/  events/  company/
scripts/        run scripts and report builders
tests/          pytest suite
reports/        backtest results and research reports
configs/        strategy, data and risk settings
```

## How to run

Python 3.11+.

```bash
python -m pip install -r requirements.txt
python -m pytest                                      # run the test suite
python scripts/run_s02.py --source synthetic          # ETF backtest, runs offline
python -m streamlit run apps/portfolio_platform.py    # local dashboard
```

Options backtests (`scripts/run_options_v53.py`) need locally downloaded ThetaData files.

## Limitations

- Options results cover one main underlying (SPY) and mostly one year (2022).
- Greeks use Black–Scholes (European approximation; no early exercise or discrete dividends).
- ETF factor results are price-only and use the current ETF list, so they carry survivorship bias.

## Next steps

- Volatility-premium strategies (e.g. IV-rank-gated iron condors), tested with the same falsification process.
- Wider out-of-sample data across more regimes and underlyings.

Full development history: [`docs/CHANGELOG.md`](docs/CHANGELOG.md).
