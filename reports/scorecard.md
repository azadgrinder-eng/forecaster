# Forecaster scorecard

Generated 2026-12-06T04:32:04+00:00. Lower Brier and log loss are better.

Questions collected: 465. Resolved yes/no: 171. Voided: 3.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 171 | 0.1599 | 0.477 | |
| v0 (median) | 171 | 0.1716 | 0.512 | +0.0118 (-0.0085 to +0.0313) |
| v0, mean of log-odds | 171 | 0.1722 | 0.515 | +0.0123 (-0.0083 to +0.0318) |
| v0, capped 2-98% | 171 | 0.1717 | 0.513 | +0.0118 (-0.0085 to +0.0313) |
| v0 + Platt scaling (5-fold CV) | 171 | 0.1731 | 0.514 | +0.0132 (-0.0060 to +0.0319) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 72 | 0.1452 | 0.454 | |
| v0 | 72 | 0.1829 | 0.558 | +0.0376 (+0.0154 to +0.0613) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 99 | 0.1705 | 0.494 | |
| v0 | 99 | 0.1635 | 0.479 | -0.0070 (-0.0364 to +0.0207) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 50 | 5% | 8% |
| 10-30% | 43 | 17% | 30% |
| 30-50% | 26 | 37% | 46% |
| 50-70% | 31 | 58% | 45% |
| 70-90% | 13 | 79% | 85% |
| 90-100% | 8 | 96% | 100% |
