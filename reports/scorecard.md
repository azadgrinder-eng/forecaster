# Forecaster scorecard

Generated 2026-12-31T04:37:44+00:00. Lower Brier and log loss are better.

Questions collected: 840. Resolved yes/no: 332. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 269 | 0.1732 | 0.518 | |
| v0 (median) | 269 | 0.1696 | 0.511 | -0.0036 (-0.0206 to +0.0130) |
| v0, mean of log-odds | 269 | 0.1703 | 0.514 | -0.0029 (-0.0198 to +0.0135) |
| v0, capped 2-98% | 269 | 0.1697 | 0.512 | -0.0036 (-0.0205 to +0.0131) |
| v0 + Platt scaling (5-fold CV) | 269 | 0.1716 | 0.517 | -0.0016 (-0.0180 to +0.0143) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 116 | 0.1723 | 0.524 | |
| v0 | 116 | 0.1965 | 0.593 | +0.0242 (+0.0015 to +0.0456) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 153 | 0.1739 | 0.515 | |
| v0 | 153 | 0.1493 | 0.449 | -0.0247 (-0.0492 to -0.0008) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 79 | 4% | 9% |
| 10-30% | 72 | 18% | 31% |
| 30-50% | 41 | 38% | 41% |
| 50-70% | 39 | 58% | 44% |
| 70-90% | 27 | 80% | 85% |
| 90-100% | 11 | 96% | 100% |
