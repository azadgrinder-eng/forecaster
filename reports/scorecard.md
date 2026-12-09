# Forecaster scorecard

Generated 2026-12-09T04:32:01+00:00. Lower Brier and log loss are better.

Questions collected: 510. Resolved yes/no: 199. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 194 | 0.1610 | 0.478 | |
| v0 (median) | 194 | 0.1664 | 0.497 | +0.0054 (-0.0144 to +0.0259) |
| v0, mean of log-odds | 194 | 0.1674 | 0.500 | +0.0064 (-0.0135 to +0.0268) |
| v0, capped 2-98% | 194 | 0.1665 | 0.498 | +0.0055 (-0.0144 to +0.0259) |
| v0 + Platt scaling (5-fold CV) | 194 | 0.1659 | 0.494 | +0.0050 (-0.0143 to +0.0239) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 78 | 0.1417 | 0.442 | |
| v0 | 78 | 0.1794 | 0.545 | +0.0377 (+0.0167 to +0.0605) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 116 | 0.1740 | 0.503 | |
| v0 | 116 | 0.1577 | 0.465 | -0.0163 (-0.0466 to +0.0137) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 58 | 4% | 7% |
| 10-30% | 47 | 17% | 28% |
| 30-50% | 33 | 38% | 48% |
| 50-70% | 35 | 58% | 46% |
| 70-90% | 13 | 79% | 85% |
| 90-100% | 8 | 96% | 100% |
