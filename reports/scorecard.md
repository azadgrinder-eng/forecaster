# Forecaster scorecard

Generated 2026-12-27T05:11:27+00:00. Lower Brier and log loss are better.

Questions collected: 780. Resolved yes/no: 313. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 262 | 0.1699 | 0.507 | |
| v0 (median) | 262 | 0.1704 | 0.513 | +0.0005 (-0.0160 to +0.0166) |
| v0, mean of log-odds | 262 | 0.1710 | 0.515 | +0.0011 (-0.0155 to +0.0173) |
| v0, capped 2-98% | 262 | 0.1704 | 0.514 | +0.0005 (-0.0160 to +0.0166) |
| v0 + Platt scaling (5-fold CV) | 262 | 0.1703 | 0.509 | +0.0004 (-0.0154 to +0.0160) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 113 | 0.1700 | 0.518 | |
| v0 | 113 | 0.2000 | 0.602 | +0.0300 (+0.0107 to +0.0500) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 149 | 0.1699 | 0.499 | |
| v0 | 149 | 0.1480 | 0.446 | -0.0219 (-0.0471 to +0.0017) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 79 | 4% | 9% |
| 10-30% | 67 | 18% | 31% |
| 30-50% | 39 | 38% | 44% |
| 50-70% | 39 | 58% | 44% |
| 70-90% | 27 | 80% | 85% |
| 90-100% | 11 | 96% | 100% |
