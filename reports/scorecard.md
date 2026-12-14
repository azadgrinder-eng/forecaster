# Forecaster scorecard

Generated 2026-12-14T04:33:41+00:00. Lower Brier and log loss are better.

Questions collected: 585. Resolved yes/no: 245. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 230 | 0.1577 | 0.473 | |
| v0 (median) | 230 | 0.1614 | 0.487 | +0.0037 (-0.0144 to +0.0209) |
| v0, mean of log-odds | 230 | 0.1623 | 0.489 | +0.0046 (-0.0137 to +0.0217) |
| v0, capped 2-98% | 230 | 0.1614 | 0.487 | +0.0037 (-0.0144 to +0.0209) |
| v0 + Platt scaling (5-fold CV) | 230 | 0.1604 | 0.482 | +0.0028 (-0.0144 to +0.0191) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 99 | 0.1468 | 0.458 | |
| v0 | 99 | 0.1821 | 0.557 | +0.0353 (+0.0162 to +0.0551) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 131 | 0.1659 | 0.485 | |
| v0 | 131 | 0.1457 | 0.433 | -0.0202 (-0.0479 to +0.0064) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 69 | 4% | 7% |
| 10-30% | 55 | 17% | 29% |
| 30-50% | 37 | 38% | 46% |
| 50-70% | 37 | 58% | 43% |
| 70-90% | 23 | 79% | 91% |
| 90-100% | 9 | 95% | 100% |
