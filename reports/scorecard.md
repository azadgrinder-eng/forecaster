# Forecaster scorecard

Generated 2026-11-29T05:01:58+00:00. Lower Brier and log loss are better.

Questions collected: 360. Resolved yes/no: 73. Voided: 2.

## Agreement check (no waiting needed)

On 172 liquid markets, v0 sits on average **9.0 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 73 | 0.2116 | 0.618 | |
| v0 (median) | 73 | 0.2299 | 0.675 | +0.0183 (-0.0112 to +0.0495) |
| v0, mean of log-odds | 73 | 0.2300 | 0.677 | +0.0184 (-0.0111 to +0.0496) |
| v0, capped 2-98% | 73 | 0.2299 | 0.676 | +0.0183 (-0.0112 to +0.0495) |
| v0 + Platt scaling (5-fold CV) | 73 | 0.2171 | 0.619 | +0.0055 (-0.0221 to +0.0330) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 32 | 0.2267 | 0.674 | |
| v0 | 32 | 0.2622 | 0.780 | +0.0355 (+0.0014 to +0.0722) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 41 | 0.1999 | 0.574 | |
| v0 | 41 | 0.2047 | 0.594 | +0.0048 (-0.0420 to +0.0524) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 17 | 4% | 18% |
| 10-30% | 17 | 15% | 41% |
| 30-50% | 13 | 38% | 54% |
| 50-70% | 17 | 58% | 47% |
| 70-90% | 7 | 78% | 71% |
| 90-100% | 2 | 97% | 100% |
