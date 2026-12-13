# Forecaster scorecard

Generated 2026-12-13T04:33:04+00:00. Lower Brier and log loss are better.

Questions collected: 570. Resolved yes/no: 241. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 229 | 0.1583 | 0.475 | |
| v0 (median) | 229 | 0.1621 | 0.489 | +0.0037 (-0.0144 to +0.0212) |
| v0, mean of log-odds | 229 | 0.1630 | 0.491 | +0.0046 (-0.0137 to +0.0221) |
| v0, capped 2-98% | 229 | 0.1621 | 0.489 | +0.0038 (-0.0144 to +0.0212) |
| v0 + Platt scaling (5-fold CV) | 229 | 0.1617 | 0.485 | +0.0033 (-0.0145 to +0.0201) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 99 | 0.1468 | 0.458 | |
| v0 | 99 | 0.1821 | 0.557 | +0.0353 (+0.0162 to +0.0551) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 130 | 0.1671 | 0.488 | |
| v0 | 130 | 0.1468 | 0.436 | -0.0203 (-0.0480 to +0.0058) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 68 | 4% | 7% |
| 10-30% | 55 | 17% | 29% |
| 30-50% | 37 | 38% | 46% |
| 50-70% | 37 | 58% | 43% |
| 70-90% | 23 | 79% | 91% |
| 90-100% | 9 | 95% | 100% |
