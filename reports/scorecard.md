# Forecaster scorecard

Generated 2026-12-02T05:05:39+00:00. Lower Brier and log loss are better.

Questions collected: 405. Resolved yes/no: 139. Voided: 2.

## Agreement check (no waiting needed)

On 193 liquid markets, v0 sits on average **9.2 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 139 | 0.1645 | 0.490 | |
| v0 (median) | 139 | 0.1697 | 0.507 | +0.0052 (-0.0141 to +0.0250) |
| v0, mean of log-odds | 139 | 0.1702 | 0.509 | +0.0057 (-0.0135 to +0.0255) |
| v0, capped 2-98% | 139 | 0.1697 | 0.507 | +0.0052 (-0.0141 to +0.0250) |
| v0 + Platt scaling (5-fold CV) | 139 | 0.1735 | 0.514 | +0.0090 (-0.0094 to +0.0275) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 59 | 0.1374 | 0.438 | |
| v0 | 59 | 0.1618 | 0.505 | +0.0244 (+0.0051 to +0.0461) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 80 | 0.1846 | 0.529 | |
| v0 | 80 | 0.1756 | 0.508 | -0.0090 (-0.0413 to +0.0211) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 42 | 5% | 7% |
| 10-30% | 36 | 17% | 31% |
| 30-50% | 21 | 38% | 48% |
| 50-70% | 23 | 57% | 39% |
| 70-90% | 9 | 78% | 78% |
| 90-100% | 8 | 96% | 100% |
