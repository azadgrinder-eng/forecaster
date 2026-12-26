# Forecaster scorecard

Generated 2026-12-26T04:34:28+00:00. Lower Brier and log loss are better.

Questions collected: 765. Resolved yes/no: 309. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 260 | 0.1701 | 0.508 | |
| v0 (median) | 260 | 0.1717 | 0.517 | +0.0016 (-0.0153 to +0.0183) |
| v0, mean of log-odds | 260 | 0.1723 | 0.519 | +0.0023 (-0.0147 to +0.0188) |
| v0, capped 2-98% | 260 | 0.1717 | 0.517 | +0.0017 (-0.0153 to +0.0183) |
| v0 + Platt scaling (5-fold CV) | 260 | 0.1712 | 0.513 | +0.0011 (-0.0150 to +0.0171) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 111 | 0.1703 | 0.520 | |
| v0 | 111 | 0.2036 | 0.612 | +0.0332 (+0.0146 to +0.0537) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 149 | 0.1699 | 0.499 | |
| v0 | 149 | 0.1480 | 0.446 | -0.0219 (-0.0471 to +0.0017) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 78 | 4% | 9% |
| 10-30% | 67 | 18% | 31% |
| 30-50% | 39 | 38% | 44% |
| 50-70% | 39 | 58% | 44% |
| 70-90% | 27 | 80% | 85% |
| 90-100% | 10 | 96% | 100% |
