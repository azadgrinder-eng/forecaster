# Forecaster scorecard

Generated 2026-12-17T04:33:26+00:00. Lower Brier and log loss are better.

Questions collected: 630. Resolved yes/no: 254. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 237 | 0.1606 | 0.481 | |
| v0 (median) | 237 | 0.1633 | 0.495 | +0.0027 (-0.0147 to +0.0202) |
| v0, mean of log-odds | 237 | 0.1642 | 0.498 | +0.0036 (-0.0140 to +0.0211) |
| v0, capped 2-98% | 237 | 0.1634 | 0.495 | +0.0028 (-0.0147 to +0.0202) |
| v0 + Platt scaling (5-fold CV) | 237 | 0.1631 | 0.491 | +0.0025 (-0.0146 to +0.0192) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 102 | 0.1509 | 0.468 | |
| v0 | 102 | 0.1825 | 0.556 | +0.0316 (+0.0139 to +0.0515) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 135 | 0.1679 | 0.490 | |
| v0 | 135 | 0.1489 | 0.448 | -0.0191 (-0.0460 to +0.0068) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 71 | 4% | 8% |
| 10-30% | 58 | 18% | 29% |
| 30-50% | 37 | 38% | 46% |
| 50-70% | 37 | 58% | 43% |
| 70-90% | 24 | 79% | 92% |
| 90-100% | 10 | 96% | 100% |
