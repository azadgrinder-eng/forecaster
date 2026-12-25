# Forecaster scorecard

Generated 2026-12-25T05:22:23+00:00. Lower Brier and log loss are better.

Questions collected: 750. Resolved yes/no: 306. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 259 | 0.1707 | 0.510 | |
| v0 (median) | 259 | 0.1723 | 0.518 | +0.0016 (-0.0158 to +0.0187) |
| v0, mean of log-odds | 259 | 0.1729 | 0.521 | +0.0022 (-0.0152 to +0.0193) |
| v0, capped 2-98% | 259 | 0.1723 | 0.519 | +0.0016 (-0.0158 to +0.0187) |
| v0 + Platt scaling (5-fold CV) | 259 | 0.1714 | 0.511 | +0.0007 (-0.0157 to +0.0165) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 110 | 0.1718 | 0.524 | |
| v0 | 110 | 0.2052 | 0.616 | +0.0334 (+0.0150 to +0.0542) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 149 | 0.1699 | 0.499 | |
| v0 | 149 | 0.1480 | 0.446 | -0.0219 (-0.0471 to +0.0017) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 78 | 4% | 9% |
| 10-30% | 66 | 18% | 32% |
| 30-50% | 39 | 38% | 44% |
| 50-70% | 39 | 58% | 44% |
| 70-90% | 27 | 80% | 85% |
| 90-100% | 10 | 96% | 100% |
