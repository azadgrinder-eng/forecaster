# Forecaster scorecard

Generated 2026-12-23T05:06:32+00:00. Lower Brier and log loss are better.

Questions collected: 720. Resolved yes/no: 304. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 258 | 0.1695 | 0.507 | |
| v0 (median) | 258 | 0.1705 | 0.514 | +0.0009 (-0.0161 to +0.0178) |
| v0, mean of log-odds | 258 | 0.1711 | 0.516 | +0.0016 (-0.0156 to +0.0186) |
| v0, capped 2-98% | 258 | 0.1705 | 0.515 | +0.0010 (-0.0160 to +0.0178) |
| v0 + Platt scaling (5-fold CV) | 258 | 0.1696 | 0.507 | +0.0000 (-0.0163 to +0.0159) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 109 | 0.1691 | 0.518 | |
| v0 | 109 | 0.2012 | 0.607 | +0.0322 (+0.0135 to +0.0534) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 149 | 0.1699 | 0.499 | |
| v0 | 149 | 0.1480 | 0.446 | -0.0219 (-0.0471 to +0.0017) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 78 | 4% | 9% |
| 10-30% | 65 | 18% | 31% |
| 30-50% | 39 | 38% | 44% |
| 50-70% | 39 | 58% | 44% |
| 70-90% | 27 | 80% | 85% |
| 90-100% | 10 | 96% | 100% |
