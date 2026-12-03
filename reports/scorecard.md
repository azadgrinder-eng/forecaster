# Forecaster scorecard

Generated 2026-12-03T05:02:03+00:00. Lower Brier and log loss are better.

Questions collected: 420. Resolved yes/no: 148. Voided: 2.

## Agreement check (no waiting needed)

On 201 liquid markets, v0 sits on average **8.9 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 148 | 0.1626 | 0.483 | |
| v0 (median) | 148 | 0.1645 | 0.492 | +0.0019 (-0.0186 to +0.0218) |
| v0, mean of log-odds | 148 | 0.1651 | 0.494 | +0.0025 (-0.0179 to +0.0224) |
| v0, capped 2-98% | 148 | 0.1645 | 0.492 | +0.0019 (-0.0186 to +0.0218) |
| v0 + Platt scaling (5-fold CV) | 148 | 0.1661 | 0.500 | +0.0035 (-0.0165 to +0.0229) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 63 | 0.1291 | 0.415 | |
| v0 | 63 | 0.1562 | 0.488 | +0.0271 (+0.0081 to +0.0484) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 85 | 0.1874 | 0.534 | |
| v0 | 85 | 0.1706 | 0.495 | -0.0168 (-0.0495 to +0.0146) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 46 | 4% | 7% |
| 10-30% | 37 | 17% | 30% |
| 30-50% | 22 | 38% | 45% |
| 50-70% | 25 | 57% | 36% |
| 70-90% | 10 | 79% | 80% |
| 90-100% | 8 | 96% | 100% |
