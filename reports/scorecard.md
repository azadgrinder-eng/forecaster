# Forecaster scorecard

Generated 2026-12-28T04:55:51+00:00. Lower Brier and log loss are better.

Questions collected: 795. Resolved yes/no: 318. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 263 | 0.1701 | 0.508 | |
| v0 (median) | 263 | 0.1698 | 0.512 | -0.0003 (-0.0164 to +0.0161) |
| v0, mean of log-odds | 263 | 0.1705 | 0.514 | +0.0004 (-0.0158 to +0.0168) |
| v0, capped 2-98% | 263 | 0.1698 | 0.512 | -0.0003 (-0.0164 to +0.0162) |
| v0 + Platt scaling (5-fold CV) | 263 | 0.1693 | 0.507 | -0.0008 (-0.0161 to +0.0148) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 113 | 0.1700 | 0.518 | |
| v0 | 113 | 0.2000 | 0.602 | +0.0300 (+0.0107 to +0.0500) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 150 | 0.1702 | 0.500 | |
| v0 | 150 | 0.1471 | 0.444 | -0.0231 (-0.0477 to +0.0012) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 79 | 4% | 9% |
| 10-30% | 68 | 18% | 31% |
| 30-50% | 39 | 38% | 44% |
| 50-70% | 39 | 58% | 44% |
| 70-90% | 27 | 80% | 85% |
| 90-100% | 11 | 96% | 100% |
