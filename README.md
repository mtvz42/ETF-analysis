# ETF Analysis

## Overview
This project performs a financial analysis of several ETFs (Exchange Traded Funds) using a **Rolling Window** approach. Unlike static "Buy & Hold" analysis which depends heavily on specific start and end dates, rolling window analysis evaluates performance over many overlapping periods (e.g., every possible 3-month period in the history). This provides a more robust measure of consistency and risk.

## ETFs Analyzed
The analysis includes the following ETFs:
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

## How to Use
1.  Ensure you have Python and Jupyter Notebook installed.
2.  Install dependencies:
    ```bash
    pip install pandas
    ```
3.  The price data is already included in the `data/` folder (`VWCE.csv`, `EIMI.csv`, `MEUD.csv`, `SWDA.csv`). To use more recent data, download the historical prices from Investing.com and replace these files, keeping the same names. The notebook reads them from `data/`, relative to the notebook itself.
4.  Open `ETFs_analysis.ipynb` and run all cells.

## Data Sources
Historical data was sourced from Investing.com.

## License

The code is released under the [MIT License](LICENSE). The price data in `data/` comes from Investing.com and is not covered by this license: it is subject to Investing.com's terms of use.
