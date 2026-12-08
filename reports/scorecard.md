# Forecaster scorecard

Generated 2026-12-08T04:32:03+00:00. Lower Brier and log loss are better.

Questions collected: 495. Resolved yes/no: 188. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 185 | 0.1600 | 0.476 | |
| v0 (median) | 185 | 0.1680 | 0.501 | +0.0080 (-0.0120 to +0.0280) |
| v0, mean of log-odds | 185 | 0.1688 | 0.504 | +0.0088 (-0.0113 to +0.0289) |
| v0, capped 2-98% | 185 | 0.1680 | 0.502 | +0.0080 (-0.0120 to +0.0281) |
| v0 + Platt scaling (5-fold CV) | 185 | 0.1674 | 0.499 | +0.0074 (-0.0115 to +0.0265) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 78 | 0.1417 | 0.442 | |
| v0 | 78 | 0.1794 | 0.545 | +0.0377 (+0.0167 to +0.0605) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 107 | 0.1734 | 0.501 | |
| v0 | 107 | 0.1597 | 0.469 | -0.0137 (-0.0448 to +0.0152) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 56 | 5% | 7% |
| 10-30% | 45 | 17% | 29% |
| 30-50% | 30 | 38% | 50% |
| 50-70% | 33 | 58% | 45% |
| 70-90% | 13 | 79% | 85% |
| 90-100% | 8 | 96% | 100% |
