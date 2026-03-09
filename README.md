# Portfolio-Asset-Allocation-Performance-Analysis


This project simulates a multi-asset investment portfolio and evaluates its performance using key financial metrics such as daily returns, cumulative returns, volatility, and Sharpe ratio.

The portfolio is constructed using randomly generated weights and analyzed using historical stock data.

🚀 Features

Random portfolio weight generation (weights sum to 1)

Portfolio normalization and capital allocation ($1,000,000 initial investment)

Daily portfolio value computation

Daily percentage return calculation

Cumulative return calculation

Risk analysis using:

Standard Deviation (Volatility)

Sharpe Ratio

Interactive visualizations using Plotly

🛠️ Tech Stack

Python

Pandas & NumPy

Plotly (Express & Graph Objects)

Matplotlib

Google Colab

📈 Workflow
1️⃣ Data Preparation

Loaded historical stock data

Sorted data by date

Normalized stock prices

2️⃣ Portfolio Construction

Generated random portfolio weights

Ensured total weight = 1

Allocated $1,000,000 across assets

Computed total portfolio daily worth

3️⃣ Performance Metrics

Daily % Return

Cumulative Return

Standard Deviation (Volatility)

Sharpe Ratio (annualized using √252 trading days)

4️⃣ Visualization

Portfolio daily returns over time

Individual stock contributions

Histogram of daily returns

📊 Key Financial Metrics Used

Cumulative Return → Overall portfolio growth

Volatility (Std Dev) → Risk measurement

Sharpe Ratio → Risk-adjusted return performance
