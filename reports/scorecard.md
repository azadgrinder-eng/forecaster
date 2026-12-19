# Forecaster scorecard

Generated 2026-12-19T04:34:52+00:00. Lower Brier and log loss are better.

Questions collected: 660. Resolved yes/no: 272. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 246 | 0.1644 | 0.492 | |
| v0 (median) | 246 | 0.1664 | 0.505 | +0.0021 (-0.0154 to +0.0194) |
| v0, mean of log-odds | 246 | 0.1671 | 0.508 | +0.0028 (-0.0148 to +0.0201) |
| v0, capped 2-98% | 246 | 0.1664 | 0.506 | +0.0021 (-0.0154 to +0.0194) |
| v0 + Platt scaling (5-fold CV) | 246 | 0.1685 | 0.507 | +0.0041 (-0.0127 to +0.0209) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 103 | 0.1565 | 0.482 | |
| v0 | 103 | 0.1893 | 0.578 | +0.0328 (+0.0140 to +0.0520) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 143 | 0.1700 | 0.499 | |
| v0 | 143 | 0.1500 | 0.452 | -0.0200 (-0.0448 to +0.0053) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 73 | 4% | 10% |
| 10-30% | 60 | 18% | 28% |
| 30-50% | 39 | 38% | 44% |
| 50-70% | 38 | 58% | 45% |
| 70-90% | 26 | 79% | 88% |
| 90-100% | 10 | 96% | 100% |
