# Market Event Reaction Analysis

## Question

How do selected ETFs behave before and after major macroeconomic events?

This project studies whether market reactions around CPI releases and FOMC rate decisions are more visible in return direction, volatility, or abnormal movement versus normal trading days.

## Data

- Price data: daily adjusted close prices from `yfinance`
- Assets: `SPY`, `QQQ`, `XLK`, `XLF`, `XLE`
- Events: CPI release dates and FOMC decision dates from 2023-2024
- Frequency: daily returns

The event dates are stored directly in the notebook so the analysis is reproducible and easy to audit. They can be extended with more CPI/FOMC dates or company earnings dates.

## Method

1. Download daily adjusted close prices.
2. Convert prices into daily percentage returns.
3. Align each event to the nearest trading session on or after the event date.
4. Build event windows from five trading days before to five trading days after each event.
5. Compute:
   - daily returns
   - cumulative event-window returns
   - pre-event and post-event volatility
   - average absolute return around events
   - abnormal absolute return versus a non-event baseline
6. Visualize average event-window behavior and compare event-day movement against normal days.

## Findings

The executed notebook found that FOMC windows had the strongest average absolute return reaction versus normal non-event days:

- XLF around FOMC events had average absolute returns about 1.21x its non-event baseline.
- SPY around FOMC events had average absolute returns about 1.19x its non-event baseline.
- QQQ around FOMC events had average absolute returns about 1.17x its non-event baseline.
- XLF around CPI events had average absolute returns about 1.15x its non-event baseline.
- XLE around FOMC events had average absolute returns about 1.13x its non-event baseline.

The main conclusion is that macro event timing showed up more clearly in volatility and absolute movement than in a reliable directional return signal. Direction varied by ETF and event type, which makes this a better event-study project than a prediction claim.

## Limitations

- Daily data can miss intraday market reactions around announcement times.
- Event lists are manually curated and should be checked before using the analysis in production.
- CPI and FOMC dates can overlap with earnings, geopolitical news, or other macro releases.
- This is descriptive analysis, not a predictive trading model.
- Transaction costs, slippage, and execution timing are not modeled.

## How To Run

```bash
cd ~/Desktop/market_event_analysis
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

Run all cells in the notebook. The notebook will create a `charts/` directory and save the main figures there.

## Resume Bullet

**Market Event Study | Python, Pandas, NumPy**

Analyzed ETF return and volatility behavior around CPI releases and FOMC decisions using Python, Pandas, and historical price data. Computed event-window returns, baseline volatility, and abnormal movement distributions across SPY, QQQ, and sector ETFs, summarizing findings with visualizations and limitations.
