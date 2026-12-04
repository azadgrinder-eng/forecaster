# Forecaster scorecard

Generated 2026-12-04T04:59:43+00:00. Lower Brier and log loss are better.

Questions collected: 435. Resolved yes/no: 154. Voided: 2.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 154 | 0.1567 | 0.468 | |
| v0 (median) | 154 | 0.1676 | 0.499 | +0.0109 (-0.0107 to +0.0326) |
| v0, mean of log-odds | 154 | 0.1682 | 0.501 | +0.0114 (-0.0102 to +0.0334) |
| v0, capped 2-98% | 154 | 0.1676 | 0.499 | +0.0109 (-0.0106 to +0.0326) |
| v0 + Platt scaling (5-fold CV) | 154 | 0.1699 | 0.505 | +0.0131 (-0.0075 to +0.0335) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 65 | 0.1252 | 0.404 | |
| v0 | 65 | 0.1640 | 0.506 | +0.0388 (+0.0155 to +0.0642) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 89 | 0.1798 | 0.515 | |
| v0 | 89 | 0.1703 | 0.494 | -0.0095 (-0.0430 to +0.0216) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 47 | 4% | 6% |
| 10-30% | 38 | 17% | 32% |
| 30-50% | 22 | 38% | 45% |
| 50-70% | 28 | 57% | 39% |
| 70-90% | 11 | 79% | 82% |
| 90-100% | 8 | 96% | 100% |
