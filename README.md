# Nifty 50 Market Analysis: Overnight Gaps, 30-Day Rallies & India VIX Regimes

A quantitative exploratory analysis of 5 years of historical Nifty 50 (^NSEI) and India VIX (^INDIAVIX) daily data to evaluate tail risk, overnight gap distribution, upside rally path risk, and volatility regimes for non-directional option selling strategies (such as Call Broken Wing Butterflies and Iron Condors).

## Dataset & Scope
- *Indices:* Nifty 50 (^NSEI) & India VIX (^INDIAVIX) via yfinance
- *Period:* 2021-12-06 to 2026-12-04 (5 years of NSE trading days)
- *Rolling Horizon:* 30 trading days (~1.5 calendar months)

## Key Findings: Nifty 50 Rolling Rallies & Gaps
- *Total 30-Trading-Day Windows Analyzed:* 1,205
- *+5.0% Upside Breach Frequency (Expiry Close):* 217 instances (18.0%)
- *+7.5% Upside Breach Frequency (Expiry Close):* 116 instances (9.6%) — historical range stayed below +7.5% in 90.4% of rolling windows
- *Intra-Window +5.0% Touch Frequency (Path Risk):* 315 instances (26.1%)
- *Intra-Window +7.5% Touch Frequency (Path Risk):* 146 instances (12.1%)
- *Peak 30-Day Rally:* +15.75% (2026-10-12 at 22,363.35 to 2026-11-25 at 25,884.50)
- *Yearly Consistency of Tail Moves:* Every full calendar year from 2022 to 2026 recorded at least one 30-day rally exceeding +12% (2022: 13.57%, 2023: 12.99%, 2024: 13.33%, 2025: 12.15%, 2026: 15.75%)
- *Overnight Gaps:* Heavily clustered within ±1%, with rare fat-tail outliers beyond ±3%

## Key Findings: India VIX Regimes vs. 30-Day Path Risk
- *Matched Trading Days:* 1,229 (VIX Min: 9.15 | Max: 31.98 | Mean: 15.01)

| India VIX Zone at Entry | 30-Day Windows | Up +5.0% Touch | Up +7.5% Touch | Down -5.0% Touch | Safe within ±5.0% |
| :--- | :---: | :---: | :---: | :---: | :---: |
| *< 12 (Low)* | 284 | 19.4% | 7.4% | 14.1% | 66.9% |
| *12 - 15 (Normal)* | 451 | 20.2% | 8.2% | 17.5% | 63.6% |
| *15 - 18 (Elevated)* | 218 | 29.8% | 9.6% | 15.1% | 55.0% |
| *> 18 (High)* | 246 | 42.3% | 27.2% | 35.0% | 24.8% |

## Strategy Risk Takeaway
- *Regime Shift Above VIX 18:* Historically, once India VIX crossed 18, the 30-day intra-window +7.5% upside touch frequency jumped roughly 3x (to 27.2%) and the probability of staying inside ±5% dropped to 24.8%, highlighting the need for wider strikes or reduced position sizing in high-volatility regimes.
- *Core Non-Directional Zone (VIX 12–18):* Offered a more balanced trade-off between option premiums and contained upside tail risk (8.2%–9.6% touch rate at +7.5%), while VIX < 12 showed the highest range stability (66.9%) but typically carries lower premiums and higher Vega expansion risk.
- *Risk Controls:* Annual 12%–15%+ rallies and occasional fat-tail overnight gaps reinforce that strict stop-loss rules and defined-risk protective wings are essential for capital preservation.

## Tools & Libraries
- *Language:* Python 3
- *Libraries:* pandas, yfinance, matplotlib
- *Environment:* Google Colab

## Notebooks
- [Nifty_gap_rally_analyzer.ipynb](Nifty_gap_rally_analyzer.ipynb) — Nifty 50 overnight gap distribution, 30-day rolling rally frequency, and intra-window path-risk analysis.
- [India_VIX_Nifty_Analysis.ipynb](India_VIX_Nifty_Analysis.ipynb) — India VIX regime segmentation vs. 30-day Nifty upside/downside path risk and comparative bar chart.
-
