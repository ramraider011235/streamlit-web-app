# 📈 Advisor App

A full-stack financial analysis and investment advisory web application built with Python and Streamlit. 
The app integrates real-time market data, machine learning models, statistical forecasting, 
quantitative portfolio optimization, and AI chatbots into a single, unified dashboard.

> Live application hosted privately. Public placeholder repo — see below for full feature documentation.
> To visit the live website please use the app URL: https://advisor-app.streamlit.app/

---

## 🗂 Application Overview

The app is organized into six functional modules, each accessible via the Streamlit sidebar navigation:

| Page | Module | Description |
|------|--------|-------------|
| `app.py` | Market Screener | Real-time market screeners + RNN macro analysis |
| `2_analysis.py` | Analysis | Fundamental & technical stock analysis |
| `3_portfolio.py` | Portfolio | Quantitative portfolio optimization |
| `4_strategy.py` | Strategy | Algorithmic trading strategy implementation |
| `5_forecast.py` | Forecast | Multi-model time series forecasting |
| `6_backtest.py` | Backtest | Strategy backtesting & performance metrics |
| `7_AI_Chatbots.py` | AI Chatbots | LangChain & Anthropic-powered AI tools |

---

## 🔍 Module Breakdown

### 1 · Market Screener (`app.py`)

The landing page surfaces real-time market intelligence across 17 curated screeners:

- **Daily Movers** — Gainers, Losers, Most Active
- **Sentiment Screens** — Trending Tickers, Most Shorted (short-squeeze setups)
- **Value Screens** — Undervalued Large Caps, Undervalued Growth Stocks
- **Growth Screens** — Growth Technology, Aggressive Small Caps, Small Cap Gainers
- **Fund Screens** — Top Mutual Funds, Solid Large/Mid-Cap Growth Funds, Conservative Foreign Funds, High Yield Bond Funds
- **Asset Classes** — Top Crypto Securities, Portfolio Anchor Securities

Additional tools:
- **Trending Tickers Enrichment** — Pulls Yahoo Finance trending symbols and augments with live price, analyst target price, and consensus rating (Strong Buy → Sell scale)
- **Multivariate RNN Analysis** — Recurrent Neural Network comparing Consumer Sentiment Index vs. Industrial Production Index to identify macro-level economic divergences

---

### 2 · Analysis (`pages/2_analysis.py`)

Deep-dive single-stock analysis with two primary modes:

**Fundamental Analysis**
- Company profile: sector, industry, address, business summary
- Key ratios: Enterprise Value, EV/Revenue, EV/EBITDA, P/E (Forward), PEG, P/B, EPS, Beta
- Dividend metrics: rate, yield, 5-year avg yield, payout ratio
- Market data: volume, market cap, float shares, short ratio, shares outstanding
- 2-year interactive price chart (Plotly)

**Technical Analysis**
- **Moving Averages** — Configurable SMA and EMA with adjustable window size and lookback period
- **MACD** — EMA-12, EMA-26, signal line with dual-panel subplot visualization
- **Bollinger Bands** — Upper/lower bands with configurable window and standard deviation multiplier

Additional modules:
- **Financial Signal Processing** — Frequency-domain analysis of price signals
- **CAPM / CAGR Ratio Analysis** — Multi-ticker Capital Asset Pricing Model and compound annual growth rate comparison

---

### 3 · Portfolio (`pages/3_portfolio.py`)

Quantitative portfolio construction and optimization tools:

| Model | Description |
|-------|-------------|
| **PCA** | Principal Component Analysis — reduces multi-asset price data to dominant risk factors |
| **Random Forest** | ML-based classification with ROC curve output |
| **Monte Carlo Cholesky** | 1,300-trial correlated simulation using Cholesky decomposition; outputs Sharpe-optimal allocation |
| **Efficient Frontier** | Markowitz mean-variance optimization — plots the risk/return frontier for the input portfolio |
| **Portfolio Optimizer** | Full Modern Portfolio Theory implementation — maximizes Sharpe ratio across asset combinations |

Data ingestion uses asynchronous `yahooquery` bulk pulls with automatic ticker validation.

---

### 4 · Strategy (`pages/4_strategy.py`)

Algorithmic trading strategy library with individual and batch execution modes:

**Moving Average Strategies**
- Optimal Double Moving Average (SMA + EWMA crossover with auto-optimized short/long windows)
- Optimal Single SMA

**Oscillator & Momentum Strategies**
- Overbought / Oversold (RSI-based)
- Support & Resistance level detection
- Strategy II — composite technical signal strategy

**Indicator Suite**
- MOM, MACD, RSI, APO, Bollinger Bands
- Linear, Quadratic (2nd & 3rd degree), KNN, Lasso, Ridge, Logistic Regression
- Pairs Correlation Trading
- Turtle Trading
- Mean Reversion & Trend Following
- Volatility Mean Reversion

---

### 5 · Forecast (`pages/5_forecast.py`)

Multi-model time series price forecasting, supporting both single tickers and lists:

| Model | Type | Notes |
|-------|------|-------|
| **Facebook Prophet** | Additive decomposition | Configurable forecast horizon up to 378 days; handles seasonality and holiday effects |
| **Stocker** | Trend analysis | Custom wrapper with configurable forecast period |
| **SARIMA** | Seasonal ARIMA | Auto-fit seasonal autoregressive model |
| **ARIMA** | Classic time series | Dual implementation (arima1 + arima2) |
| **Monte Carlo Simulation** | Stochastic paths | Two variants (A & B) generating probabilistic price distributions |
| **Monte Carlo Cholesky** | Correlated MC | 13,000 iterations with log-return modeling from 2012 baseline |
| **Univariate RNN** | Deep learning | LSTM/RNN-based single-variable price forecasting |
| **Regression** | Supervised ML | Auto-selects best model from Linear, Quadratic-2, Quadratic-3, KNN |

---

### 6 · Backtest (`pages/6_backtest.py`)

Rigorous historical strategy validation with performance attribution:

**Single Ticker Mode**
- *Returns Analysis* — Cumulative returns, return distribution histogram, rolling 21-day annualized volatility, drawdown chart
- *Strategy Comparison* — Backtests SMA or Double SMA Crossover vs. Buy & Hold with auto-optimized window selection

**Portfolio Mode**
- Equal-weight portfolio backtesting across any set of tickers
- Per-asset and aggregate metrics in a single view

**Performance Metrics (all modes)**

| Metric | Description |
|--------|-------------|
| Total Return | Full-period compounded return |
| Annual Return | Annualized CAGR |
| Annual Volatility | Annualized standard deviation |
| Sharpe Ratio | Risk-adjusted return |
| Max Drawdown | Peak-to-trough loss |
| Win Rate | % of days with positive return |
| Best / Worst Day | Tail event captures |

Strategy comparison outputs a plain-language recommendation: **USE STRATEGY** or **BUY & HOLD** based on outperformance delta.

---

### 7 · AI Chatbots (`pages/7_AI_Chatbots.py`)

Integrated AI tooling:

- **Simple LangChain Chatbot** — Conversational interface powered by LangChain for general financial Q&A
- **Modified Chatbot-A** — Extended chatbot variant with custom behavior
- **Document Q&A with Anthropic** — Upload and query documents using Anthropic's Claude API for context-aware answers over proprietary research, filings, or reports

---

## 🛠 Tech Stack

**Framework & UI**
- Python 3.x, Streamlit

**Data Sources**
- `yfinance` — Historical OHLCV price data
- `yahooquery` — Fundamentals, financials, analyst data, trending tickers
- `yahoo_fin` (custom `src.data` wrapper) — Screener feeds

**Machine Learning & Statistics**
- `scikit-learn` — Regression, Random Forest, KNN, PCA
- `numpy`, `pandas` — Data manipulation
- Custom RNN / LSTM implementations

**Forecasting**
- `prophet` (Facebook/Meta) — Additive time series decomposition
- `statsmodels` — ARIMA, SARIMA
- Monte Carlo simulation (custom + Cholesky)

**Visualization**
- `plotly` — Interactive charts (OHLC, scatter, subplots)
- `matplotlib` — Static charts (backtest, returns analysis)

**AI / NLP**
- `langchain` — Chatbot orchestration
- `anthropic` — Claude API for document Q&A
- `python-dotenv` — Secure API key management

---

## 📁 Project Structure

