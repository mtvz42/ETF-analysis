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
The notebook aligns all datasets to a common starting date to ensure a fair comparison. It then calculates returns for a user-defined rolling window (default: 63 trading days, approx. 3 months).

### Key Metrics (KPIs)
- **Average Rolling Return**: Expected return over the window.
- **Volatility (Standard Deviation)**: Risk measure.
- **Sharpe Ratio**: Risk-adjusted return (Total Risk).
- **Sortino Ratio**: Risk-adjusted return (Downside Risk only).
- **Win Rate**: Percentage of positive periods.
- **CAGR**: Compound Annual Growth Rate (for Buy & Hold comparison).

## Results

With the data included in the repository (14/01/2020 to 25/11/2025) and the default window of 63 trading days (about 3 months):

| ETF | Average rolling return | Volatility | Sharpe | Sortino | Win rate | Total return | CAGR (buy & hold) |
|---|---:|---:|---:|---:|---:|---:|---:|
| VWCE | 3.27% | 6.37% | 0.51 | 0.72 | 74.81% | 81.26% | 10.67% |
| EIMI | 2.18% | 7.20% | 0.30 | 0.51 | 61.48% | 35.07% | 5.26% |
| MEUD | 2.79% | 6.57% | 0.42 | 0.55 | 71.04% | 58.99% | 8.23% |
| SWDA | 3.48% | 6.54% | 0.53 | 0.74 | 75.51% | 90.54% | 11.62% |

The two global ETFs (SWDA and VWCE) had the best risk-adjusted returns and the highest share of positive 3-month periods; emerging markets (EIMI) had the lowest return with the highest volatility.

Over time, the four ETFs move almost together: the 63-day rolling returns (smoothed with a 21-day moving average) are strongly correlated, and SWDA and VWCE almost overlap. Seen this way, the differences between them are small.

![Rolling 63-day returns of VWCE, EIMI, MEUD and SWDA over time](images/rolling_returns.png)

The differences become clear when looking at the distribution of the returns of all the 63-day periods: the global ETFs have higher and more consistent returns, while EIMI has a wider spread and more negative periods.

![Distribution of the rolling 63-day returns of SWDA, VWCE, MEUD and EIMI](images/rolling_returns_distribution.png)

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
3.  Choose the data source in the *Settings* at the top of the third code cell of the notebook:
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
