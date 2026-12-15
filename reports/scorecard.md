# Forecaster scorecard

Generated 2026-12-15T04:33:07+00:00. Lower Brier and log loss are better.

Questions collected: 600. Resolved yes/no: 247. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 232 | 0.1570 | 0.472 | |
| v0 (median) | 232 | 0.1602 | 0.484 | +0.0032 (-0.0152 to +0.0208) |
| v0, mean of log-odds | 232 | 0.1611 | 0.487 | +0.0041 (-0.0144 to +0.0218) |
| v0, capped 2-98% | 232 | 0.1602 | 0.484 | +0.0032 (-0.0152 to +0.0208) |
| v0 + Platt scaling (5-fold CV) | 232 | 0.1597 | 0.480 | +0.0026 (-0.0150 to +0.0195) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 101 | 0.1455 | 0.455 | |
| v0 | 101 | 0.1790 | 0.549 | +0.0335 (+0.0150 to +0.0533) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 131 | 0.1659 | 0.485 | |
| v0 | 131 | 0.1457 | 0.433 | -0.0202 (-0.0479 to +0.0064) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 69 | 4% | 7% |
| 10-30% | 56 | 18% | 29% |
| 30-50% | 37 | 38% | 46% |
| 50-70% | 37 | 58% | 43% |
| 70-90% | 23 | 79% | 91% |
| 90-100% | 10 | 96% | 100% |
