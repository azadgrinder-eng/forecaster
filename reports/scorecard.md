# Forecaster scorecard

Generated 2026-12-18T04:33:49+00:00. Lower Brier and log loss are better.

Questions collected: 645. Resolved yes/no: 267. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 243 | 0.1662 | 0.497 | |
| v0 (median) | 243 | 0.1682 | 0.510 | +0.0020 (-0.0159 to +0.0190) |
| v0, mean of log-odds | 243 | 0.1689 | 0.512 | +0.0027 (-0.0153 to +0.0198) |
| v0, capped 2-98% | 243 | 0.1682 | 0.510 | +0.0020 (-0.0158 to +0.0190) |
| v0 + Platt scaling (5-fold CV) | 243 | 0.1692 | 0.507 | +0.0029 (-0.0140 to +0.0192) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 103 | 0.1565 | 0.482 | |
| v0 | 103 | 0.1893 | 0.578 | +0.0328 (+0.0140 to +0.0520) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 140 | 0.1733 | 0.507 | |
| v0 | 140 | 0.1526 | 0.459 | -0.0207 (-0.0468 to +0.0056) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 72 | 4% | 10% |
| 10-30% | 59 | 18% | 29% |
| 30-50% | 39 | 38% | 44% |
| 50-70% | 38 | 58% | 45% |
| 70-90% | 25 | 79% | 88% |
| 90-100% | 10 | 96% | 100% |
