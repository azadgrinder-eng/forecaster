# Forecaster scorecard

Generated 2026-12-21T04:34:15+00:00. Lower Brier and log loss are better.

Questions collected: 690. Resolved yes/no: 289. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 250 | 0.1657 | 0.497 | |
| v0 (median) | 250 | 0.1672 | 0.507 | +0.0015 (-0.0153 to +0.0177) |
| v0, mean of log-odds | 250 | 0.1679 | 0.510 | +0.0022 (-0.0148 to +0.0185) |
| v0, capped 2-98% | 250 | 0.1673 | 0.508 | +0.0016 (-0.0153 to +0.0177) |
| v0 + Platt scaling (5-fold CV) | 250 | 0.1673 | 0.503 | +0.0016 (-0.0146 to +0.0169) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 106 | 0.1604 | 0.494 | |
| v0 | 106 | 0.1921 | 0.586 | +0.0317 (+0.0142 to +0.0511) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 144 | 0.1696 | 0.499 | |
| v0 | 144 | 0.1489 | 0.450 | -0.0207 (-0.0464 to +0.0044) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 75 | 4% | 9% |
| 10-30% | 62 | 18% | 29% |
| 30-50% | 39 | 38% | 44% |
| 50-70% | 38 | 58% | 45% |
| 70-90% | 26 | 79% | 88% |
| 90-100% | 10 | 96% | 100% |
