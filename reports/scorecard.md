# Forecaster scorecard

Generated 2026-12-20T04:33:55+00:00. Lower Brier and log loss are better.

Questions collected: 675. Resolved yes/no: 278. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 247 | 0.1637 | 0.490 | |
| v0 (median) | 247 | 0.1658 | 0.504 | +0.0021 (-0.0151 to +0.0191) |
| v0, mean of log-odds | 247 | 0.1665 | 0.506 | +0.0028 (-0.0144 to +0.0201) |
| v0, capped 2-98% | 247 | 0.1658 | 0.504 | +0.0021 (-0.0150 to +0.0192) |
| v0 + Platt scaling (5-fold CV) | 247 | 0.1669 | 0.503 | +0.0032 (-0.0133 to +0.0196) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 104 | 0.1551 | 0.478 | |
| v0 | 104 | 0.1876 | 0.574 | +0.0325 (+0.0140 to +0.0521) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 143 | 0.1700 | 0.499 | |
| v0 | 143 | 0.1500 | 0.452 | -0.0200 (-0.0448 to +0.0053) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 74 | 4% | 9% |
| 10-30% | 60 | 18% | 28% |
| 30-50% | 39 | 38% | 44% |
| 50-70% | 38 | 58% | 45% |
| 70-90% | 26 | 79% | 88% |
| 90-100% | 10 | 96% | 100% |
