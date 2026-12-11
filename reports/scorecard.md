# Forecaster scorecard

Generated 2026-12-11T04:33:13+00:00. Lower Brier and log loss are better.

Questions collected: 540. Resolved yes/no: 227. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 219 | 0.1519 | 0.457 | |
| v0 (median) | 219 | 0.1576 | 0.475 | +0.0057 (-0.0128 to +0.0237) |
| v0, mean of log-odds | 219 | 0.1583 | 0.478 | +0.0064 (-0.0121 to +0.0245) |
| v0, capped 2-98% | 219 | 0.1576 | 0.476 | +0.0057 (-0.0128 to +0.0237) |
| v0 + Platt scaling (5-fold CV) | 219 | 0.1594 | 0.480 | +0.0075 (-0.0102 to +0.0249) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 93 | 0.1311 | 0.416 | |
| v0 | 93 | 0.1694 | 0.520 | +0.0383 (+0.0190 to +0.0593) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 126 | 0.1673 | 0.487 | |
| v0 | 126 | 0.1489 | 0.443 | -0.0184 (-0.0455 to +0.0085) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 65 | 4% | 6% |
| 10-30% | 51 | 17% | 27% |
| 30-50% | 37 | 38% | 46% |
| 50-70% | 36 | 58% | 44% |
| 70-90% | 22 | 78% | 91% |
| 90-100% | 8 | 96% | 100% |
