# Time-Series Analysis — Trading Guide App

## Project Overview

This project is a multi-page [Streamlit](https://streamlit.io/) web application for exploring publicly traded stocks. It combines live market-data retrieval, technical-analysis charts, a short-horizon closing-price forecast, and Capital Asset Pricing Model (CAPM) calculations.

The application is launched from `Trading_App.py`. Streamlit automatically exposes the Python files in `pages/` as additional application pages.

## Problem Statement / Objective

Provide a single interactive interface that lets a user:

- inspect company information and historical price data for a ticker;
- view technical indicators over several selectable periods;
- generate a 30-day closing-price forecast from downloaded historical prices; and
- calculate CAPM beta and expected return against the S&P 500 series.

The source code presents this as an informational trading guide. It does not contain investment-advice logic or guarantees about forecasts.

## Key Features

- **Stock analysis:** company summary, sector, employee count, website, selected fundamentals, recent historical data, and daily close-price change.
- **Interactive charts:** line or candlestick price charts with selectable 5-day, 1-month, 6-month, YTD, 1-year, 5-year, and maximum-history views.
- **Technical indicators:** Relative Strength Index (RSI), 50-period simple moving average (SMA), and Moving Average Convergence Divergence (MACD).
- **Stock prediction:** a 30-step ARIMA forecast of closing prices, with a displayed RMSE score calculated from a 30-observation holdout.
- **CAPM for a stock basket:** beta and CAPM expected-return tables for selected stocks, along with raw and normalized price charts.
- **CAPM for one stock:** beta, calculated return, and a scatter plot of stock returns against S&P 500 returns with a fitted line.
- **Configured interface theme:** Streamlit theme values are defined in `.streamlit/config.toml`.

## Project Architecture / Workflow

```text
User in browser
       |
       v
Trading_App.py (Streamlit landing page)
       |
       +--> pages/Stock_Analysis.py
       |      +--> Yahoo Finance via yfinance
       |      +--> pages/utils/plotly_figure.py
       |
       +--> pages/Stock_Prediction.py
       |      +--> Yahoo Finance via yfinance
       |      +--> pages/utils/model_train.py (ADF, scaling, ARIMA, RMSE)
       |      +--> pages/utils/plotly_figure.py
       |
       +--> pages/CAPM_Return.py
       |      +--> Yahoo Finance stock closes + FRED S&P 500 series
       |      +--> pages/utils/capm_functions.py
       |
       +--> pages/CAPM_Beta.py
              +--> Yahoo Finance stock close + FRED S&P 500 series
              +--> pages/utils/capm_functions.py
```

All data processing occurs in the Streamlit process. The repository has no separate backend service, database, REST API, or persisted application dataset.

## Project Folder Structure

```text
Time-Series-Analysis-main/
├── Trading_App.py                         # Streamlit landing page and app entry point
├── app.png                                # Landing-page image asset
├── requirements.txt                       # Pinned Python dependency list
├── setup.py                               # Package metadata for `time_series`
├── TA_Lib-0.4.24-cp310-cp310-win_amd64.whl # Bundled Windows/Python 3.10 wheel
├── .streamlit/
│   └── config.toml                        # Streamlit visual theme
├── pages/                                 # Streamlit multipage application views
│   ├── Stock_Analysis.py                  # Company details, data table, and technical charts
│   ├── Stock_Prediction.py                # 30-day ARIMA forecast page
│   ├── CAPM_Return.py                     # Multi-stock CAPM beta/return page
│   ├── CAPM_Beta.py                       # Single-stock CAPM beta/return page
│   └── utils/
│       ├── plotly_figure.py               # Plotly tables and technical-analysis figures
│       ├── model_train.py                 # Forecast data preparation, ARIMA, and evaluation
│       ├── capm_functions.py              # CAPM charts, normalization, returns, and beta helpers
│       └── __init__.py
└── time_series.egg-info/                  # Generated package metadata
```

The outer directory also contains `Time-Series-Analysis-main.zip` and `__MACOSX/` metadata from the archive extraction. They are not used by the application. The `__pycache__/` directories and `time_series.egg-info/` contents are generated artifacts; they are not runtime source modules.

## Technologies & Libraries Used

| Area | Libraries / tools evidenced in the project |
| --- | --- |
| User interface | Streamlit 1.12.2 |
| Market-data retrieval | `yfinance` 0.1.74; `pandas-datareader` (for FRED) |
| Data handling | pandas 1.4.3, NumPy 1.23.2 |
| Charts | Plotly 5.10.0, Plotly Express |
| Technical analysis | `pandas-ta` 0.3.14b0 |
| Forecasting and statistics | statsmodels 0.13.2, scikit-learn 1.1.2 |
| Packaging | setuptools (`setup.py`) |

`requirements.txt` contains additional packages beyond the imports used directly by the application. A Windows CPython 3.10 TA-Lib wheel is bundled, but the source files import `pandas_ta`, not the `talib` package.

## Dataset / Input Data

No static dataset is stored in the repository. The application downloads data at runtime:

| Page | Source | Data used |
| --- | --- | --- |
| Stock Analysis | Yahoo Finance, through `yfinance` | ticker metadata and historical OHLCV price data |
| Stock Prediction | Yahoo Finance, through `yfinance` | closing prices from `2024-01-01` onward |
| CAPM Return / CAPM Beta | Yahoo Finance + FRED, through `yfinance` and `pandas_datareader` | selected-stock closing prices and FRED's `sp500` series |

For the CAPM pages, stock and S&P 500 records are converted to dates and inner-joined, so only matching dates are retained. Available data and results therefore depend on the live upstream services, selected ticker, and date range.

## Methodology / Processing Pipeline

### Stock analysis

1. The user enters a ticker and start/end dates.
2. The page requests ticker metadata and historical data from Yahoo Finance.
3. It displays company fields, two fundamental-metric tables, a daily-close change, and the last ten rows of historical data.
4. The user selects a time period, a line/candlestick chart, and an indicator. Plotly renders the price and indicator figures.

### Technical indicators

- **RSI:** computed from the closing-price series using `pandas_ta.rsi`; the chart includes 70 and 30 reference lines.
- **SMA:** a 50-period simple moving average of close is drawn with Open, High, Low, and Close lines.
- **MACD:** `pandas_ta.macd` is used to calculate MACD, its signal, and histogram values. The figure renders the MACD and signal series.

### CAPM pages

1. Download selected stock closing prices and FRED `sp500` observations for the selected number of years.
2. Merge the sources on date.
3. Calculate daily percentage returns as `(current - previous) / previous * 100`; the first return is set to zero.
4. Calculate beta as the slope from `numpy.polyfit(S&P 500 daily returns, stock daily returns, 1)`.
5. Calculate the market-return estimate as the mean S&P 500 daily return multiplied by 252.
6. Calculate expected return as `rf + beta * (rm - rf)`, where the implementation sets `rf` (risk-free rate) to `0`.

The multi-stock page also displays raw and first-observation-normalized price charts. The individual-stock page shows the return scatter plot and the fitted line.

## Models / Algorithms

### ARIMA closing-price forecast

`pages/utils/model_train.py` implements the forecasting workflow:

1. Download the close-price series starting on `2024-01-01`.
2. Compute and retain a 7-observation rolling mean.
3. Apply the Augmented Dickey–Fuller test repeatedly, differencing the rolling-mean series until the returned p-value is at most `0.05`. The number of differences becomes `d`.
4. Standardize the rolling-mean values with `StandardScaler`.
5. Fit `statsmodels.tsa.arima.model.ARIMA` with order **(30, d, 30)**.
6. Forecast 30 steps and inverse-transform the predicted close values.

### Forecast evaluation

The RMSE shown by the prediction page is calculated by withholding the final 30 standardized rolling-mean observations, fitting the same ARIMA specification to the preceding data, and comparing the 30 predictions against that holdout. The displayed RMSE is therefore in the standardized scale, because evaluation occurs before inverse scaling.

## Results / Outputs

The repository does not include saved model files, fixed evaluation results, notebooks, or result reports. Results are generated interactively from live data:

- Plotly tables and charts on the analysis and CAPM pages.
- A displayed ARIMA holdout RMSE and a 30-row forecast table/chart on the prediction page.
- CAPM beta and expected-return values for the selected stock(s).

`app.png` is a 1920×1080 image displayed on the application landing page.

## Installation / Setup

The source does not declare a Python version. The included TA-Lib wheel targets **Windows 64-bit with CPython 3.10**, but it is not imported by the application source. Create an environment compatible with the pinned package versions, then install the requirements:

```powershell
cd "Time-Series-Analysis-main"
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The CAPM pages import `pandas_datareader`, but this package is not listed in `requirements.txt`. Install it separately to run those pages:

```powershell
python -m pip install pandas-datareader
```

Do not rely on `pip install .` alone: `setup.py` defines `get_requirements()` but returns an empty list, so package installation does not install the requirements file's dependencies.

## How to Run the Project

From the project directory, start Streamlit with the landing-page script:

```powershell
streamlit run Trading_App.py
```

Open the local URL reported by Streamlit. Use the sidebar page navigation to open **Stock Analysis**, **Stock Prediction**, **CAPM Return**, or **CAPM Beta**.

The application requires network access to retrieve Yahoo Finance data; the CAPM pages also require access to FRED through `pandas-datareader`.

## Example Usage

### Inspect a stock

1. Open **Stock Analysis**.
2. Enter `AAPL` (the built-in default) and choose a date range.
3. Choose a period such as **1Y**, select **Line** or **Candle**, then choose RSI, Moving Average, or MACD.

### Generate a forecast

1. Open **Stock Prediction**.
2. Enter a ticker such as `AAPL`.
3. Review the displayed RMSE, forecast table, and chart. The page always produces a 30-step forecast.

### Calculate CAPM values

1. Open **CAPM Return** and choose from the page's predefined ticker options (`TSLA`, `AAPL`, `NFLX`, `MGM`, `MSFT`, `AMZN`, `NVDA`, `GOOGL`) and a 1–10 year period; or open **CAPM Beta** for one of the same ticker options.
2. Review the merged data, beta values, expected returns, and charts.

## Limitations / Known Issues

- The app depends on live Yahoo Finance and FRED responses; it has no offline data fallback.
- The prediction input begins at the hard-coded date `2024-01-01`, regardless of the date on which the app is run.
- Forecast dates are consecutive calendar days, so the output can include non-trading days.
- The forecast is based on a 7-observation rolling mean and a fixed ARIMA `(30, d, 30)` order; there is no parameter search, saved model, or alternative-model comparison in the code.
- The prediction page evaluates RMSE on standardized values, not inverse-transformed price values.
- CAPM expected return assumes a zero risk-free rate and annualizes mean daily S&P 500 returns using 252 trading days.
- `Stock_Analysis.py` accesses several ticker metadata keys before checking whether downloaded price data is empty, so invalid or incomplete ticker metadata can cause a page failure.
- `CAPM_Return.py` catches errors broadly and only displays “Please select valid stocks and years,” so it does not expose the underlying download or processing error.
- `pandas-datareader` is required by both CAPM pages but omitted from `requirements.txt`; `setup.py` also does not install the listed requirements.

## Future Improvements

The repository does not include a future roadmap. Based on the current implementation, potential improvements would be to make the data/configuration assumptions user-configurable, provide clearer data-retrieval errors, use a trading-day calendar for forecast dates, document or validate supported environments, and compare forecasting approaches. These are suggestions rather than features currently implemented.

## Author / Project Information

- **Package name:** `time_series`
- **Package version:** `0.0.1`
- **Author recorded in `setup.py`:** Ayushi
- **Email recorded in `setup.py`:** `techclasses0810@gmail.com`

No license, repository URL, release history, notebook, or formal project documentation is included in the inspected files.
