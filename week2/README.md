# Week 2 Project: Stock Market Crash 2008, Insights from Sector Data

- **Programme:** PIIP internship, Global Next Consulting India Private Limited (GNCIPL)
- **Week:** 2
- **Author:** Nisha Kumari, B.Tech ECE, NIT Sikkim
- **Data:** daily prices for the S&P 500 and the nine SPDR sector ETFs, 1 January 2007 to 31 December 2010, from Yahoo Finance through `yfinance`, dividend-adjusted, with Stooq CSV downloads as a fallback

## What this project is

Four years of prices, one question asked four ways: how deep was the 2008 crash and when did it happen, did every sector fall by the same amount, how did day-to-day volatility behave, and did the sectors start moving together.

This is exploratory data analysis. No model is trained, nothing is predicted, and no trading idea is tested. The output is a set of measurements on the same window of data, each one written down with the number it produced.

The nine sector ETFs are XLF (financials), XLE (energy), XLU (utilities), XLP (consumer staples), XLY (consumer discretionary), XLV (health care), XLI (industrials), XLK (technology) and XLB (materials). They all existed before 2007, which is why this window works.

## Approach

- **Peak and trough** are the highest close in the window and the lowest close after that peak. Using closes rather than intraday highs and lows keeps the fall a number anyone can check against the chart.
- **Drawdown** is each day's distance below the highest close reached so far. That makes the depth comparable across the period and is how risk is usually reported.
- **Sectors are rebased to 100 on the peak date**, so the nine lines start together and what is left to see is return rather than price level. A sector at 60 has lost 40% of what it was worth at the peak.
- **Volatility** is the standard deviation of daily returns over a rolling 30 trading days, multiplied by the square root of 252 to put it on an annual scale. A calm year runs near 12%; a crisis month at 60% or more.
- **Correlation** is measured on daily returns in three windows: a calm one from January to June 2007, before the credit problems were public; the crisis from 15 September 2008, the first trading day after Lehman, to the 9 March 2009 low; and 2010, to check whether the change lasted.
- **One set of figures.** Every chart is saved into `figures/` and the saved PNG is the only version of it, so the notebook, the report and the slides all show the same image rather than three similar ones.

## Results

The S&P 500 peaked at 1,565.15 on 9 October 2007 and bottomed at 676.53 on 9 March 2009. That is a fall of **56.8%**, over 517 calendar days and 355 trading days. Every trading day in 2009 was below the peak. At the end of 2010 the index was back to 1,257.64, still 19.7% below the peak, so it had not recovered within the window.

| Sector | Peak to trough | Peak to December 2010 | January 2007 to December 2010 |
| --- | --- | --- | --- |
| Financials | -81.6% | -51.5% | -52.3% |
| Industrials | -62.3% | -10.2% | +7.8% |
| Materials | -56.7% | -3.3% | +22.8% |
| Consumer discretionary | -56.6% | +4.2% | +3.3% |
| Technology | -51.4% | -4.5% | +13.5% |
| Energy | -47.9% | -5.1% | +28.4% |
| Utilities | -42.5% | -13.6% | -1.2% |
| Health care | -38.3% | -7.6% | +1.4% |
| Consumer staples | -28.5% | +14.3% | +23.7% |

Financials fell 81.6% and consumer staples 28.5%: a gap of 53 percentage points between the worst and the best sector. Seven of the nine were still below their peak at the end of 2010.

Volatility averaged **15.6%** in 2007 and peaked at **81.2%** on 21 November 2008, about five times the calm level. It averaged 26.9% across the whole of 2009, so the crisis level did not end when the crash did.

Average correlation between the nine sectors went from **0.67** in the calm window to **0.80** in the crisis window, and stayed at 0.81 through 2010. The sectors stopped diversifying each other exactly when that mattered most. The largest one-day fall in the index was 9.03% on 15 October 2008; the largest one-day rise was 11.58% on 13 October 2008.

![The S&P 500 across the four years, with the peak and the trough marked](figures/sp500.png)

![The same fall read as distance below the peak](figures/drawdown.png)

![The nine sectors rebased to 100 at the peak](figures/sectors_indexed.png)

![Sector falls from the peak to 9 March 2009](figures/sectors_bars.png)

![Rolling 30-day annualised volatility](figures/volatility.png)

![Sector correlation in the calm window and in the crisis window](figures/correlation.png)

## What these numbers do not tell you

1. **Prices are not the economy.** A share price is what buyers and sellers agreed on that day. It is not output, employment or lending, so a chart of prices cannot tell you how much damage the recession did.
2. **The sector ETFs are proxies.** XLF is not "the financial industry"; it is a fund holding a particular list of large companies. Those lists changed over the period, so part of any difference between sectors is a difference in which companies sat in the fund.
3. **Correlation is not causation.** When nine sectors all fall together, the arithmetic says they moved together. It does not say which one caused it. The usual reading is that a funding shock hit everything at once, but that is an interpretation, not a result.
4. **The window is a choice.** 2007 to 2010 was picked because it contains the crash. Change the start date and the peak, the trough and every percentage here change with it. The calm window is six months long; a different six months would give a slightly different baseline.

One more thing worth saying out loud: in hindsight the crash looks obvious. In September 2008 the index was only about 20% below its high and plenty of commentary was still calm. A drawdown chart drawn afterwards is not a forecast.

## What is in this folder

| File | What it is |
| --- | --- |
| `stock_market_crash_2008.ipynb` | The notebook. Downloads the prices, computes every number above and saves the figures. Saved with its outputs. |
| `Week2_Report_Stock_Market_Crash_2008.pdf` | The three-page written report for the submission. |
| `Week2_Stock_Market_Crash_2008.pptx` | The presentation deck, nine slides. |
| `Week2_Stock_Market_Crash_2008.pdf` | The same deck as a PDF. |
| `figures/sp500.png` | The index across the window, with the peak and the trough marked. |
| `figures/drawdown.png` | Distance below the running peak. |
| `figures/sectors_indexed.png` | The nine sectors rebased to 100 at the peak. |
| `figures/sectors_bars.png` | Sector falls from the peak to 9 March 2009, in order. |
| `figures/volatility.png` | Rolling 30-day annualised volatility. |
| `figures/correlation.png` | Correlation heatmaps for the calm window and the crisis window. |

## How to run

```
pip install numpy pandas matplotlib seaborn yfinance
```

Then open `stock_market_crash_2008.ipynb` and run it top to bottom.

The first code cell downloads the prices, so it needs an internet connection. If Yahoo Finance is unavailable the notebook falls back to Stooq CSV downloads and prints which source it used, so the numbers can be reproduced either way. Running it writes the six figures into `figures/` and the tables into `outputs/` (`prices.csv`, `metrics.json`, `sectors_rebased.csv`, `sector_returns.csv`, `volatility.csv`, `drawdown.csv`, `corr_calm.csv`, `corr_crisis.csv`, `corr_2010.csv`). The report and the slides take their numbers from those files, so no figure in either was typed by hand.
