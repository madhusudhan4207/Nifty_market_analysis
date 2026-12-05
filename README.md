# Nifty 50 Market Analysis: Overnight Gaps & 30-Day Rolling Rallies

A quantitative exploratory analysis of 5 years of historical Nifty 50 (^NSEI) daily price data to evaluate tail risk, overnight gap distribution, and upside rally frequency for non-directional option selling strategies (such as Call Broken Wing Butterflies).

## Dataset & Scope
- *Index:* Nifty 50 (^NSEI) via yfinance
- *Period:* 2021-12-06 to 2026-12-04 (5 years of NSE trading days)
- *Rolling Horizon:* 30 trading days (~1.5 calendar months)

## Key Findings
- *Total 30-Trading-Day Windows Analyzed:* 1,205
- *+5.0% Upside Breach Frequency:* 217 instances (18.0%)
- *+7.5% Upside Breach Frequency:* 116 instances (9.6%) — historical range stayed below +7.5% in 90.4% of rolling windows.
- - *Intra-Window +5.0% Touch Frequency (Path Risk):* 315 instances (26.1%)
- - *Intra-Window +7.5% Touch Frequency (Path Risk):* 146 instances (12.1%)
- - *Peak 30-Day Rally:* +15.75% (2026-10-12 at 22,363.35 to 2026-11-25 at 25,884.50)
- *Yearly Consistency of Tail Moves:* Every full calendar year from 2022 to 2026 recorded at least one 30-day rally exceeding +12% (2022: 13.57%, 2023: 12.99%, 2024: 13.33%, 2025: 12.15%, 2026: 15.75%)
- *Overnight Gaps:* Heavily clustered within ±1%, with rare fat-tail outliers beyond ±3%

## Strategy Risk Takeaway
While ~90% of historical 30-trading-day windows remained within a +7.5% upside cushion, annual 12%–15%+ rallies and occasional fat-tail overnight gaps confirm that strict stop-loss rules and defined-risk protective wings are essential for capital preservation.

## Tools & Libraries
- *Language:* Python 3
- *Libraries:* pandas, yfinance, matplotlib
- *Environment:* Google Colab

## Notebook
- [Nifty_gap_rally_analyzer.ipynb](Nifty_gap_rally_analyzer.ipynb) — Contains data extraction, rolling return calculations, summary statistics, and visualizations.
-
