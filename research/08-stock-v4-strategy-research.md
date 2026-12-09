# Stock V4 research and qualification results

Four of the five Stock V4 finalists grew a simulated $5,000 investment during the final evaluation. All five finished behind both SPY and QQQ, and none met the original qualification criteria. The strongest finalist by annualized return was Trend Moderate. The smallest drawdown belonged to Trend Conservative.

## Research design

The study evaluated trend, momentum and breakout strategies across eight stocks. SPY and QQQ served as passive equity benchmarks. Training covered 2015–2019, followed by validation in 2020–2022. Secondary validation in 2023–2024 covered 502 trading sessions and 20 candidates. Five configurations were then frozen for the final evaluation.

![Stock V4 candidate selection workflow](../Charts/32-stock-v4-workflow.png)

![Training, validation, secondary validation and final evaluation periods](../Charts/33-stock-v4-research-periods.png)

## Final evaluation

Each portfolio started with $5,000. The final evaluation ran from **January 2, 2025 through November 30, 2026**, covering **479 trading sessions**.

| Portfolio | Final value | Annualized return | Maximum drawdown | Sharpe ratio |
| --- | ---: | ---: | ---: | ---: |
| Trend Defensive | $5,673.44 | 6.87% | -14.69% | 0.511 |
| Trend Moderate | $5,831.37 | 8.43% | -18.17% | 0.519 |
| Trend Conservative | $5,518.03 | 5.32% | -11.14% | 0.510 |
| Momentum Conservative | $5,592.58 | 6.07% | -14.16% | 0.515 |
| Breakout Conservative | $4,957.90 | -0.44% | -16.45% | 0.007 |
| SPY | $6,335.96 | 13.27% | -18.75% | 0.792 |
| QQQ | $6,448.99 | 14.33% | -22.77% | 0.679 |

### Growth of the initial capital

Trend Moderate ended at $5,831.37, the highest value among the five finalists. SPY ended at $6,335.96 and QQQ at $6,448.99. Breakout Conservative was the only finalist that ended below its starting capital, at $4,957.90.

![Final value of each portfolio from a common $5,000 start](../Charts/34-stock-v4-final-portfolio-value.png)

![Annualized returns of the five finalists, SPY and QQQ](../Charts/35-stock-v4-annualized-return.png)

### Drawdown and risk-adjusted return

Trend Conservative recorded the smallest peak-to-trough loss at 11.14%, with a 5.32% annualized return. Trend Moderate earned 8.43% annualized and experienced an 18.17% drawdown. Both benchmarks had deeper drawdowns than any finalist, yet both also achieved higher Sharpe ratios than every finalist over this period.

![Maximum drawdown by portfolio during the final evaluation](../Charts/36-stock-v4-maximum-drawdown.png)

![Sharpe ratio by portfolio during the final evaluation](../Charts/37-stock-v4-sharpe-ratio.png)

## Expanded experiments

A later experiment evaluated nine standalone and 108 combined portfolios. Across those 117 portfolios, the study recorded 468 execution backtests and 1,404 cash-policy evaluations. A recent-period screen identified 43 portfolios, including 39 combined portfolios.

A separate cost stress test covered 45 portfolios. At five times the baseline modeled costs, all 45 remained profitable in every tested period under each of three cash policies. At ten times baseline costs, 44 of 45 did so under each policy. These counts measure profitability under the modeled assumptions. They do not establish the fills or returns a live account would achieve.

![Scale of the expanded experiments and cost stress results](../Charts/38-stock-v4-expanded-experiments.png)

## Research decision

The original five finalists fell short of qualification. The later screen supplied additional candidates for investigation. Because it used a different candidate set and revisited historical data, its 43 passes cannot be counted as qualifications in the original frozen test. A fresh evaluation period would be needed to assess whether those later results persisted.

![Original qualification outcome and separate follow-up screen](../Charts/39-stock-v4-qualification.png)

*Source: Stock V4 research notebook, including the saved final-evaluation and expanded-experiment outputs. All performance figures are historical simulations.*

Copyright © 2026 Elias Tooma. All rights reserved.
