# Forecaster scorecard

Generated 2026-12-12T04:33:02+00:00. Lower Brier and log loss are better.

Questions collected: 555. Resolved yes/no: 235. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 224 | 0.1550 | 0.466 | |
| v0 (median) | 224 | 0.1621 | 0.489 | +0.0070 (-0.0114 to +0.0248) |
| v0, mean of log-odds | 224 | 0.1629 | 0.491 | +0.0079 (-0.0108 to +0.0257) |
| v0, capped 2-98% | 224 | 0.1621 | 0.489 | +0.0071 (-0.0114 to +0.0248) |
| v0 + Platt scaling (5-fold CV) | 224 | 0.1628 | 0.490 | +0.0078 (-0.0105 to +0.0249) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 96 | 0.1399 | 0.440 | |
| v0 | 96 | 0.1794 | 0.550 | +0.0395 (+0.0205 to +0.0589) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 128 | 0.1664 | 0.486 | |
| v0 | 128 | 0.1491 | 0.443 | -0.0173 (-0.0447 to +0.0093) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 67 | 4% | 7% |
| 10-30% | 52 | 17% | 29% |
| 30-50% | 37 | 38% | 46% |
| 50-70% | 37 | 58% | 43% |
| 70-90% | 23 | 79% | 91% |
| 90-100% | 8 | 96% | 100% |
