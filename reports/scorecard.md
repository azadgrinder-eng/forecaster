# Forecaster scorecard

Generated 2026-12-30T04:57:24+00:00. Lower Brier and log loss are better.

Questions collected: 825. Resolved yes/no: 330. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 268 | 0.1704 | 0.508 | |
| v0 (median) | 268 | 0.1681 | 0.508 | -0.0023 (-0.0187 to +0.0146) |
| v0, mean of log-odds | 268 | 0.1688 | 0.510 | -0.0017 (-0.0181 to +0.0152) |
| v0, capped 2-98% | 268 | 0.1681 | 0.509 | -0.0023 (-0.0187 to +0.0146) |
| v0 + Platt scaling (5-fold CV) | 268 | 0.1689 | 0.512 | -0.0016 (-0.0177 to +0.0145) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 116 | 0.1723 | 0.524 | |
| v0 | 116 | 0.1965 | 0.593 | +0.0242 (+0.0015 to +0.0456) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 152 | 0.1690 | 0.497 | |
| v0 | 152 | 0.1465 | 0.443 | -0.0226 (-0.0469 to +0.0005) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 79 | 4% | 9% |
| 10-30% | 71 | 18% | 30% |
| 30-50% | 41 | 38% | 41% |
| 50-70% | 39 | 58% | 44% |
| 70-90% | 27 | 80% | 85% |
| 90-100% | 11 | 96% | 100% |
