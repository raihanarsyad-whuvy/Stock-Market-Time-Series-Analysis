# Stock Market Time Series Analysis: Apple vs Microsoft

## 1. Project Overview

This project performs a time series analysis of historical stock market data for Apple Inc. (AAPL) and Microsoft Corporation (MSFT) using Python.

The objective is to explore historical stock price movements, identify trends, analyze trading volume, and compare the historical market behavior of both companies.

The project applies data analysis and visualization techniques to transform raw financial data into meaningful insights.

## 2. Project Objectives

The main objectives are:

- Collect historical stock market data for Apple and Microsoft.
- Inspect and prepare financial time series data.
- Analyze historical closing prices.
- Calculate weekly and monthly stock price summaries.
- Calculate 20-day and 200-day moving averages.
- Compare trading volume between both companies.
- Visualize historical price and volume trends.
- Generate a final comparative analysis.

## 3. Dataset Information

| Attribute | Description |
|---|---|
| Data Source | Yahoo Finance |
| Data Collection Library | yfinance |
| Companies | Apple (AAPL), Microsoft (MSFT) |
| Historical Period | Approximately 5 years |
| Data Frequency | Daily |
| Main Variables | Open, High, Low, Close, Volume |
| Format | CSV |

Historical market data was collected using the `yfinance` Python library.

The dataset contains daily trading information for both companies.

## 4. Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation and analysis |
| yfinance | Historical stock data collection |
| Matplotlib | Data visualization |
| Jupyter Notebook | Interactive analysis |
| GitHub | Project documentation and version control |

## 5. Project Workflow

The project follows these analytical stages:

1. Project setup and library installation.
2. Historical stock data collection.
3. Data understanding and quality inspection.
4. Data cleaning and preparation.
5. Exploratory data analysis.
6. Closing price visualization.
7. Weekly and monthly time series resampling.
8. Moving average analysis.
9. Trading volume comparison.
10. Final analysis and business insights.
11. Project validation and documentation.

## 6. Data Analysis Methods

### 6.1 Exploratory Data Analysis

The analysis includes descriptive statistics, average closing prices, daily returns, volatility, and trading volume.

### 6.2 Time Series Resampling

Daily stock prices are aggregated into weekly and monthly frequencies using Pandas `.resample()`.

### 6.3 Moving Average Analysis

Two moving average indicators are calculated:

- MA20: 20-day moving average.
- MA200: 200-day moving average.

These indicators help identify short-term and long-term historical price trends.

### 6.4 Trading Volume Analysis

Trading activity is compared using:

- Average daily volume.
- Median daily volume.
- Maximum daily volume.
- Total trading volume.
- 20-day rolling average volume.

## 7. Data Visualizations

The project generates the following visualizations:

| Visualization | Description |
|---|---|
| apple_closing_price.png | Historical Apple closing prices |
| microsoft_closing_price.png | Historical Microsoft closing prices |
| closing_prices_comparison.png | Closing price comparison |
| normalized_stock_prices.png | Normalized stock price comparison |
| weekly_prices.png | Weekly stock price trends |
| monthly_prices.png | Monthly stock price trends |
| apple_moving_averages.png | Apple MA20 and MA200 |
| microsoft_moving_averages.png | Microsoft MA20 and MA200 |
| trading_volume_comparison.png | Daily trading volume comparison |
| average_trading_volume.png | Average daily trading volume |
| volume_moving_average.png | 20-day volume moving average |
| final_stock_performance.png | Final normalized performance comparison |

## 8. Key Findings
The analysis evaluates:

- Differences in historical stock price behavior.
- Relative price performance over the observation period.
- Short-term and long-term moving average signals.
- Differences in trading activity.
- Historical volatility and trading volume patterns.

**Note:** Insert the actual numerical findings from the final analysis before publishing this project. No performance or investment conclusions should be assumed without checking the calculated results.

## 9. Project Structure

```text
Stock-Market-Time-Series-Analysis/
│
├── data/
│   ├── apple_stock.csv
│   ├── microsoft_stock.csv
│   ├── combined_closing_prices.csv
│   ├── combined_trading_volumes.csv
│   └── final_stock_analysis_summary.csv
│
├── notebooks/
│   └── stock_analysis.ipynb
│
├── visualizations/
│   ├── apple_closing_price.png
│   ├── microsoft_closing_price.png
│   ├── closing_prices_comparison.png
│   ├── normalized_stock_prices.png
│   ├── weekly_prices.png
│   ├── monthly_prices.png
│   ├── apple_moving_averages.png
│   ├── microsoft_moving_averages.png
│   ├── trading_volume_comparison.png
│   ├── average_trading_volume.png
│   ├── volume_moving_average.png
│   └── final_stock_performance.png
│
├── README.md
└── requirements.txt
```

## 10. Installation and Usage

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd Stock-Market-Time-Series-Analysis
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
notebooks/stock_analysis.ipynb
```

Run the notebook cells sequentially.

## 11. Limitations

- Historical performance does not guarantee future results.
- Stock prices are affected by multiple market and economic factors.
- Moving averages are lagging indicators.
- Trading volume alone does not fully represent market liquidity.
- The project is intended for educational and analytical purposes, not investment recommendations.

## 12. Author

**Data Analyst Portfolio Project**

Developed using Python, Pandas, yfinance, Matplotlib, and Jupyter Notebook.

## 13. Project URL

**GitHub Repository:**  
(https://roadmap.sh/projects/stock-price-time-series)

**Project Notebook:**  
notebooks/stock_analysis.ipynb