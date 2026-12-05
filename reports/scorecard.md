# Forecaster scorecard

Generated 2026-12-05T04:32:00+00:00. Lower Brier and log loss are better.

Questions collected: 450. Resolved yes/no: 164. Voided: 3.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 164 | 0.1591 | 0.475 | |
| v0 (median) | 164 | 0.1700 | 0.509 | +0.0109 (-0.0093 to +0.0311) |
| v0, mean of log-odds | 164 | 0.1707 | 0.511 | +0.0116 (-0.0087 to +0.0320) |
| v0, capped 2-98% | 164 | 0.1701 | 0.509 | +0.0109 (-0.0092 to +0.0311) |
| v0 + Platt scaling (5-fold CV) | 164 | 0.1732 | 0.516 | +0.0141 (-0.0051 to +0.0330) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 68 | 0.1452 | 0.454 | |
| v0 | 68 | 0.1815 | 0.556 | +0.0363 (+0.0131 to +0.0614) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 96 | 0.1690 | 0.490 | |
| v0 | 96 | 0.1619 | 0.475 | -0.0071 (-0.0375 to +0.0221) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 50 | 5% | 8% |
| 10-30% | 41 | 17% | 32% |
| 30-50% | 24 | 37% | 42% |
| 50-70% | 28 | 57% | 39% |
| 70-90% | 13 | 79% | 85% |
| 90-100% | 8 | 96% | 100% |
