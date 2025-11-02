Individual Project: Datascience and Advanced Programming 2025-2026

Title: Stock performance of sportswear brands and the impact of major sporting events
Category: Data analysis and visualization / Finance & Markets


Problem Statement

Global sportswear companies such as Nike, Adidas, Puma, and Lululemon are leaders in the sports industry and major publicly traded firms with significant market capitalization. Every few years, global sporting events such as “the Olympic Games” or “the FIFA World Cup” attract massive attention and generate enormous media exposure for these brands.
The main goal of this project is to explore whether such events have a measurable impact on the stock performance of these companies. Specifically, the project aims to analyze if there is a short-term sport event effect, an increase in stock prices or returns around the time of these major events, or if the financial markets remain unaffected. Additionally, sporting events will be categorized into different types (e.g., global tournaments, regional competitions, and brand-specific campaigns) to assess whether certain kinds of events produce stronger market reactions than others.


Planned Approach & Technologies

The financial data will be collected directly through the yfinance API, which provides historical stock prices from Yahoo Finance. The companies analyzed will include Nike (NKE), Adidas (ADS.DE), Puma (PUM.DE), and Lululemon (LULU).
The analysis will be implemented in Python using the following tools:
1.	pandas and NumPy for data cleaning and return calculations
2.	matplotlib and seaborn for visualization of price trends
3.	moving averages, and correlations; an event study approach comparing returns before and after major sporting events (e.g., Tokyo 2021 Olympics, Qatar 2022 World Cup), grouped by event category. 
A Jupyter Notebook will summarize the main results.


Expected Challenges & Solutions

First, there are different stock exchanges and currencies. A key challenge will be to synchronize time zones and convert returns to comparable units.
Second, the noise in short-term fluctuations. I will use rolling averages and statistical summaries to smooth results.
Finally, to isolate the event effect and control potential bias, I will use consistent time windows before and after each event when comparing returns.


Success Criteria

The project will be considered successful if it automatically retrieves all stock data via yfinance, correctly computes returns, volatility, and correlations, produces clear visualizations (price trends, correlations, and event comparisons by category) and provides an informed interpretation of whether major sporting events significantly influence sportswear brand stock performance.


Stretch Goals (if time)

1.	Extend the analysis to other brands (e.g., Under Armour, ASICS)
2.	Compare these companies’performance to market indices (e.g., S&P 500)
3.	Create an interactive dashboard using Plotly or Streamlit
