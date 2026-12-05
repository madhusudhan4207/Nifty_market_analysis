# Nifty 50 Market Analysis: Gaps, 30-Day Rallies, India VIX Regimes & Iron Condor Ranges

A quantitative exploratory analysis of 5 years of historical Nifty 50 (^NSEI) and India VIX (^INDIAVIX) daily data to evaluate tail risk, overnight gap distribution, volatility regimes, and symmetric vs. asymmetric range probabilities for non-directional option selling strategies (Call Broken Wing Butterflies and Iron Condors).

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
- *Peak 30-Day Rally (Expiry Close):* +15.75% (2026-10-12 at 22,363.35 to 2026-11-25 at 25,884.50)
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

## Key Findings: Iron Condor Symmetric vs. Asymmetric Ranges (30 Days)
- *Windows Analyzed:* 1,205 (Worst 30-Day Intra-Window Drop: -13.51% | Biggest Intra-Window Rally: +16.05%)

| Iron Condor Range | Expiry Safe % | Intra-Window Path Safe % | Put Side Touch % | Call Side Touch % |
| :--- | :---: | :---: | :---: | :---: |
| *±5.0% (Symmetric)* | 73.4% | 55.2% | 19.7% | 26.1% |
| *±6.0% (Symmetric)* | 80.3% | 66.7% | 13.8% | 19.6% |
| *±7.5% (Symmetric)* | 87.1% | 80.4% | 7.5% | 12.1% |
| *-6.0% to +5.0% (Put Wider)* | 76.0% | 60.5% | 13.8% | 26.1% |
| *-7.5% to +5.0% (Put Wider)* | 78.7% | 66.4% | 7.5% | 26.1% |
| *-5.0% to +7.5% (Call Wider)* | 81.8% | 68.2% | 19.7% | 12.1% |

## Strategy Risk Takeaway
- *Regime Shift Above VIX 18:* Historically, once India VIX crossed 18, the 30-day intra-window +7.5% upside touch frequency jumped roughly 3x (to 27.2%) and the probability of staying inside ±5% dropped to 24.8%, underscoring the importance of wider strikes or reduced position sizing during high-volatility regimes.
- *Core Non-Directional Zone (VIX 12–18):* Offered a more balanced trade-off between option premiums and contained upside tail risk (8.2%–9.6% touch rate at +7.5%), while VIX < 12 showed the highest range stability (66.9%) but typically carries lower premiums and higher Vega expansion risk.
- *Bullish Drift & Asymmetric Structuring:* Across every symmetric Iron Condor width tested, Call-side touches exceeded Put-side touches by ~5–6 percentage points. Shifting a 12.5% total width toward the Call side (-5.0% to +7.5%) improved historical expiry safety (81.8% vs. 78.7%) and path safety (68.2% vs. 66.4%) over a Put-wider setup (-7.5% to +5.0%), though downside moves typically carry faster implied volatility expansion risk.
- *Risk Controls:* Annual 12%–15%+ rallies, -13.5% drawdowns, and fat-tail overnight gaps reinforce that strict stop-loss rules and defined-risk protective wings remain vital for capital preservation.

## Tools & Libraries
- *Language:* Python 3
- *Libraries:* pandas, yfinance, matplotlib
- *Environment:* Google Colab

## Notebooks
- [Nifty_gap_rally_analyzer.ipynb](Nifty_gap_rally_analyzer.ipynb) — Nifty 50 overnight gap distribution, 30-day rolling rally frequency, and intra-window path-risk analysis.
- [India_VIX_Nifty_Analysis.ipynb](India_VIX_Nifty_Analysis.ipynb) — India VIX regime segmentation vs. 30-day Nifty upside/downside path risk and comparative bar chart.
- [Nifty_Iron_Condor_Range_Analysis.ipynb](Nifty_Iron_Condor_Range_Analysis.ipynb) — Symmetric vs. asymmetric 30-day Iron Condor expiry-safe, path-safe, and Put vs. Call breach comparison.
-
