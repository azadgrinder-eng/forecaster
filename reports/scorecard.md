# Forecaster scorecard

Generated 2026-12-16T04:34:03+00:00. Lower Brier and log loss are better.

Questions collected: 615. Resolved yes/no: 252. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 236 | 0.1583 | 0.475 | |
| v0 (median) | 236 | 0.1618 | 0.491 | +0.0034 (-0.0140 to +0.0206) |
| v0, mean of log-odds | 236 | 0.1627 | 0.494 | +0.0044 (-0.0130 to +0.0216) |
| v0, capped 2-98% | 236 | 0.1618 | 0.492 | +0.0035 (-0.0139 to +0.0207) |
| v0 + Platt scaling (5-fold CV) | 236 | 0.1631 | 0.494 | +0.0048 (-0.0120 to +0.0214) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 101 | 0.1455 | 0.455 | |
| v0 | 101 | 0.1790 | 0.549 | +0.0335 (+0.0150 to +0.0533) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 135 | 0.1679 | 0.490 | |
| v0 | 135 | 0.1489 | 0.448 | -0.0191 (-0.0460 to +0.0068) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 71 | 4% | 8% |
| 10-30% | 57 | 18% | 28% |
| 30-50% | 37 | 38% | 46% |
| 50-70% | 37 | 58% | 43% |
| 70-90% | 24 | 79% | 92% |
| 90-100% | 10 | 96% | 100% |
