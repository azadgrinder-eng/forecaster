# Forecaster scorecard

Generated 2027-01-01T04:42:20+00:00. Lower Brier and log loss are better.

Questions collected: 855. Resolved yes/no: 379. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 286 | 0.1664 | 0.500 | |
| v0 (median) | 286 | 0.1629 | 0.493 | -0.0034 (-0.0197 to +0.0122) |
| v0, mean of log-odds | 286 | 0.1635 | 0.495 | -0.0029 (-0.0192 to +0.0128) |
| v0, capped 2-98% | 286 | 0.1629 | 0.494 | -0.0034 (-0.0197 to +0.0123) |
| v0 + Platt scaling (5-fold CV) | 286 | 0.1635 | 0.492 | -0.0028 (-0.0188 to +0.0125) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 125 | 0.1672 | 0.510 | |
| v0 | 125 | 0.1894 | 0.573 | +0.0223 (+0.0017 to +0.0428) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 161 | 0.1657 | 0.493 | |
| v0 | 161 | 0.1423 | 0.431 | -0.0234 (-0.0475 to -0.0002) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 88 | 4% | 8% |
| 10-30% | 76 | 18% | 29% |
| 30-50% | 41 | 38% | 41% |
| 50-70% | 39 | 58% | 44% |
| 70-90% | 29 | 79% | 83% |
| 90-100% | 13 | 95% | 100% |
