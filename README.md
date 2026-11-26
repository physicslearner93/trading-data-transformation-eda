# Preparing Market and Macro Data: Apple, Microsoft, GDP and Inflation

Can raw stock prices and economic series be cleaned and aligned well enough to test whether inflation moves tech stock returns?

## Key findings

- Apple and Microsoft monthly returns move together (correlation about 0.59, 118 months, June 2014 to March 2024). Holding both gives less diversification than two unrelated stocks.
- The monthly change in core inflation has almost no linear link to either stock (about -0.08 for Apple, -0.07 for Microsoft). The notebook notes this does not rule out lagged or non-linear effects, for example through interest rates.
- Apple's 1-week rolling volatility over the last 63 trading days (to May 3, 2024) ranged from about 0.4% to 3.0% per day, with a median near 1.0%. The peak came on May 3, 2024, when the stock rose about 6.0% in one day.
- The cleaning found 3 missing Apple closing prices. They were forward-filled after sorting oldest to newest, so no future price was used.

## What I did

- Loaded four sources: Apple and Microsoft daily prices (2,517 rows each), quarterly GDP (309 rows) and monthly core inflation (675 rows).
- Removed `$` signs, cast columns to numeric and date types, and aligned inflation dates to month-end.
- Interpolated monthly inflation to weekly (2,931 rows) and averaged it to quarterly (225 rows). Standardized GDP to mean 0 and standard deviation 1.
- Plotted Apple's open and close prices and a closing-price histogram for the last three months.
- Built a correlation heatmap of monthly returns against inflation change, and rolling volatility computed on daily returns, not price levels.
- Saved all cleaned datasets for later modeling projects.

## Tools

Python, pandas, NumPy, matplotlib, seaborn.

## Files

| File | What it is |
|---|---|
| `Preparing-for-data-analysis-project.ipynb` | Completed notebook with outputs, charts and written interpretation |
| `Preparing-for-data-analysis-project.html` | HTML export of the notebook |
| `transformed_data/apple_cleaned.csv` | Cleaned Apple prices with daily returns |
| `transformed_data/microsoft_cleaned.csv` | Cleaned Microsoft prices with daily returns |
| `transformed_data/apple_last_3_months_volatility.csv` | Rolling volatility, last three months |
| `transformed_data/gdp_standardized.csv` | Quarterly GDP with standardized column |
| `transformed_data/inflation_monthly_aligned.csv` | Monthly inflation at month-end dates |
| `transformed_data/inflation_weekly.csv` | Inflation interpolated to weekly |
| `transformed_data/inflation_quarterly.csv` | Inflation averaged to quarterly |
| `transformed_data/monthly_returns_inflation_merged.csv` | Monthly returns merged with inflation change |
| `NOTICE.md` | Terms of use |

The raw input files are NOT included. The notebook reads them from a public GitHub repository provided with the course, so it needs an internet connection to rerun.

## How to view

Open the notebook on GitHub, or in Jupyter. All outputs are saved, so you do not need to rerun it.

## About this project

Completed for the Udacity AI Trading Strategies Nanodegree (submitted for project review, November 2026). Starter materials and project specifications belong to Udacity. The analysis and write-up are my own. See NOTICE.md. If you are a current Udacity student, do not copy this work; submitting it is a violation of the Udacity Honor Code.
