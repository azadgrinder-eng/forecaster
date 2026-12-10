# Forecaster scorecard

Generated 2026-12-10T04:32:30+00:00. Lower Brier and log loss are better.

Questions collected: 525. Resolved yes/no: 214. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 207 | 0.1566 | 0.467 | |
| v0 (median) | 207 | 0.1628 | 0.488 | +0.0062 (-0.0129 to +0.0255) |
| v0, mean of log-odds | 207 | 0.1637 | 0.491 | +0.0071 (-0.0117 to +0.0265) |
| v0, capped 2-98% | 207 | 0.1628 | 0.489 | +0.0062 (-0.0128 to +0.0255) |
| v0 + Platt scaling (5-fold CV) | 207 | 0.1625 | 0.487 | +0.0060 (-0.0128 to +0.0244) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 88 | 0.1355 | 0.426 | |
| v0 | 88 | 0.1750 | 0.534 | +0.0395 (+0.0196 to +0.0611) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 119 | 0.1721 | 0.498 | |
| v0 | 119 | 0.1537 | 0.454 | -0.0184 (-0.0480 to +0.0105) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 61 | 4% | 7% |
| 10-30% | 49 | 17% | 29% |
| 30-50% | 34 | 38% | 47% |
| 50-70% | 36 | 58% | 44% |
| 70-90% | 19 | 79% | 89% |
| 90-100% | 8 | 96% | 100% |
