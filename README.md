# ETF Analysis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mtvz42/ETF-analysis/blob/main/ETFs_analysis.ipynb)

## Overview
Compare **any ETFs** with a **Rolling Window** analysis. Unlike static "Buy & Hold" analysis, which depends heavily on specific start and end dates, rolling window analysis evaluates performance over many overlapping periods (e.g., every possible 3-month period in the history). This provides a more robust measure of consistency and risk.

You choose the ETFs and where the prices come from:
- **Yahoo Finance**: list the tickers you want and the notebook downloads the latest prices with yfinance;
- **CSV files**: historical prices exported from Investing.com, placed in the `data/` folder.

See [How to Use](#how-to-use) to set them up, or try it in the browser with *Open in Colab*.

## Example: the ETFs analysed here
The results below use four ETFs as an example, with the CSV files included in `data/`:
- **VWCE**: Vanguard FTSE All-World UCITS ETF (USD) Accumulating
- **EIMI**: iShares Core MSCI Emerging Markets IMI UCITS ETF (Acc)
- **MEUD**: Amundi Core Stoxx Europe 600 UCITS ETF Acc
- **SWDA**: iShares Core MSCI World UCITS ETF USD (Acc)

## Methodology
The notebook aligns all datasets to a common starting date to ensure a fair comparison. It then calculates returns for every rolling window of each length listed in `WINDOWS` (default: 63, 126 and 252 trading days, i.e. about 3 months, 6 months and 1 year), so you can check whether the comparison depends on the holding period.

### Key Metrics (KPIs)
- **Average Rolling Return**: Expected return over the window, also shown **annualized** so that different windows can be compared.
- **Volatility (Standard Deviation)**: Risk measure.
- **Return / Volatility**: Risk-adjusted return (Total Risk), annualized. Like a Sharpe Ratio, but without subtracting a risk-free rate: it is meant for comparing the ETFs with each other.
- **Sortino Ratio**: Risk-adjusted return (Downside Risk only), annualized, with the standard downside deviation (root mean square of the losses over all windows).
- **Win Rate**: Percentage of positive periods.
- **Worst Period**: Lowest return among all the windows.
- **CAGR**: Compound Annual Growth Rate (for Buy & Hold comparison).

### A note on overlapping windows
Consecutive windows share almost all their days, so they are not independent observations. The number of independent (non-overlapping) periods is roughly the length of the history divided by the window: with the ~6 years of data included here, about 23 for 3-month windows, 11 for 6-month windows and only 5 for 1-year windows. This is why the analysis stops at 1 year: 3-year windows would need a much longer history (the notebook prints a warning when a window has fewer than 5 independent periods).

## Results

With the data included in the repository (14/01/2020 to 25/11/2025). Returns and ratios are annualized; the win rate and the worst period refer to the window itself.

| Window | ETF | Avg. return (ann.) | Return / volatility (ann.) | Sortino (ann.) | Win rate | Worst period |
|---|---|---:|---:|---:|---:|---:|
| 3 months | SWDA | 14.67% | 1.06 | 1.96 | 75.5% | -18.08% |
| | VWCE | 13.74% | 1.03 | 1.88 | 74.8% | -18.35% |
| | MEUD | 11.63% | 0.85 | 1.50 | 71.0% | -23.57% |
| | EIMI | 9.01% | 0.61 | 1.12 | 61.5% | -22.11% |
| 6 months | SWDA | 14.60% | 1.16 | 3.31 | 76.2% | -14.96% |
| | VWCE | 13.64% | 1.12 | 3.16 | 75.1% | -14.44% |
| | MEUD | 12.10% | 0.98 | 2.34 | 77.4% | -16.35% |
| | EIMI | 8.66% | 0.62 | 1.62 | 64.5% | -16.47% |
| 1 year | SWDA | 14.75% | 1.11 | 6.34 | 85.2% | -13.92% |
| | VWCE | 13.61% | 1.06 | 5.36 | 83.8% | -13.81% |
| | MEUD | 11.88% | 0.99 | 3.88 | 82.2% | -15.29% |
| | EIMI | 7.29% | 0.51 | 1.40 | 65.5% | -18.75% |

Buy & hold over the whole period:

| ETF | Total return | CAGR |
|---|---:|---:|
| SWDA | 90.54% | 11.62% |
| VWCE | 81.26% | 10.67% |
| MEUD | 58.99% | 8.23% |
| EIMI | 35.07% | 5.26% |

The ranking is the same at every horizon: the two global ETFs (SWDA and VWCE) had the best risk-adjusted returns, followed by Europe (MEUD), while emerging markets (EIMI) had the lowest return and the lowest share of positive periods. Once annualized, the return/volatility ratio is roughly stable across the three windows, so the comparison does not depend on the holding period chosen. The Sortino ratio instead grows with the window, because longer windows have fewer and smaller losing periods; with only ~5 independent 1-year periods, its 1-year values are the least reliable numbers in the table.

The annualized average return is higher than the CAGR (e.g. 13.6% against 10.7% for VWCE): the average of returns exceeds the compound growth when returns vary (volatility drag), and rolling windows give more weight to the central part of the history than to its first and last days.

Over time, the four ETFs move largely together: their 1-year rolling returns are strongly correlated, and SWDA and VWCE almost overlap. EIMI fell earlier and further in 2021-2022.

![Rolling 1-year returns of VWCE, EIMI, MEUD and SWDA over time](images/rolling_returns.png)

The differences become clear when looking at the distribution of the returns of all the periods. With the same horizontal scale in each panel, the chart also shows how the spread of the returns widens as the window gets longer, while the share of positive periods rises.

![Distribution of the rolling 3-month, 6-month and 1-year returns of SWDA, VWCE, MEUD and EIMI](images/rolling_returns_distribution.png)

*Box: middle 50% of the periods · line: median · diamond: mean · whiskers: 5th–95th percentile.*

These figures describe the past and depend on the period analysed: they are not a forecast and not investment advice.

## How to Use

**In the browser, nothing to install:** click *Open in Colab* above, then *Runtime → Run all*. A setup cell at the top of the notebook downloads the data and installs yfinance automatically. To try other ETFs, change `DATA_SOURCE` and `TICKERS` as described below.

**On your computer:**

1.  Ensure you have Python and Jupyter Notebook installed.
2.  Install the dependencies:
    ```bash
    pip install -r requirements.txt
    ```
3.  Choose the data source in the *Settings* at the top of the third code cell of the notebook, and the windows to analyse in `WINDOWS` (rolling returns section):
    - `DATA_SOURCE = "csv"` (default): uses the price data in the `data/` folder, one `<name>.csv` file per ETF listed in `TICKERS`. The included files (`VWCE.csv`, `EIMI.csv`, `MEUD.csv`, `SWDA.csv`) reproduce the results above. To use other ETFs, export their historical data from Investing.com in the same format (columns `Data` and `Ultimo`, date `dd.mm.yyyy`, decimal comma, as in the Italian version of the site).
    - `DATA_SOURCE = "yahoo"`: downloads the latest prices from Yahoo Finance with [yfinance](https://github.com/ranaroussi/yfinance), so you can analyse up-to-date data or other ETFs. Edit the `TICKERS` dictionary with the Yahoo Finance tickers you want, e.g. `'CSPX': 'CSSPX.MI'`.
4.  Open `ETFs_analysis.ipynb` and run all cells.

### Notes on Yahoo Finance data

- The analysis starts from the latest first date among the selected ETFs. On Yahoo Finance, **MEUD** (`MEUD.MI`) has prices only from February 2024, so with the default tickers the analysis covers a much shorter period than with the CSV files: remove MEUD from `TICKERS` for a longer history.
- yfinance is not an official Yahoo API: if Yahoo changes its website, downloads can stop working until the library is updated (`pip install -U yfinance`).
- Use accumulating ETFs (or check the dividends): the analysis uses closing prices, which do not include distributed dividends.

## Data Sources
The data in `data/` was sourced from Investing.com (Borsa Italiana prices). With `DATA_SOURCE = "yahoo"`, prices are downloaded from Yahoo Finance.

## License

The code is released under the [MIT License](LICENSE). The price data in `data/` comes from Investing.com and is not covered by this license: it is subject to Investing.com's terms of use.
