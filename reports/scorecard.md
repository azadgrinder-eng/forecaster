# Forecaster scorecard

Generated 2026-12-22T04:39:30+00:00. Lower Brier and log loss are better.

Questions collected: 705. Resolved yes/no: 300. Voided: 4.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 256 | 0.1693 | 0.507 | |
| v0 (median) | 256 | 0.1696 | 0.513 | +0.0003 (-0.0170 to +0.0176) |
| v0, mean of log-odds | 256 | 0.1704 | 0.515 | +0.0011 (-0.0163 to +0.0186) |
| v0, capped 2-98% | 256 | 0.1696 | 0.513 | +0.0003 (-0.0170 to +0.0176) |
| v0 + Platt scaling (5-fold CV) | 256 | 0.1709 | 0.511 | +0.0016 (-0.0147 to +0.0182) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 109 | 0.1691 | 0.518 | |
| v0 | 109 | 0.2012 | 0.607 | +0.0322 (+0.0135 to +0.0534) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 147 | 0.1694 | 0.498 | |
| v0 | 147 | 0.1462 | 0.443 | -0.0233 (-0.0486 to +0.0018) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 77 | 4% | 9% |
| 10-30% | 64 | 18% | 30% |
| 30-50% | 39 | 38% | 44% |
| 50-70% | 39 | 58% | 44% |
| 70-90% | 27 | 80% | 85% |
| 90-100% | 10 | 96% | 100% |
