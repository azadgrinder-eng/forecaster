# Forecaster scorecard

Generated 2026-11-30T05:02:06+00:00. Lower Brier and log loss are better.

Questions collected: 375. Resolved yes/no: 77. Voided: 2.

## Agreement check (no waiting needed)

On 179 liquid markets, v0 sits on average **9.2 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 77 | 0.2153 | 0.624 | |
| v0 (median) | 77 | 0.2339 | 0.682 | +0.0187 (-0.0101 to +0.0468) |
| v0, mean of log-odds | 77 | 0.2343 | 0.684 | +0.0190 (-0.0097 to +0.0474) |
| v0, capped 2-98% | 77 | 0.2340 | 0.682 | +0.0187 (-0.0101 to +0.0468) |
| v0 + Platt scaling (5-fold CV) | 77 | 0.2213 | 0.630 | +0.0060 (-0.0215 to +0.0312) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 33 | 0.2201 | 0.657 | |
| v0 | 33 | 0.2543 | 0.758 | +0.0342 (+0.0010 to +0.0699) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 44 | 0.2116 | 0.599 | |
| v0 | 44 | 0.2187 | 0.625 | +0.0071 (-0.0371 to +0.0514) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 18 | 4% | 17% |
| 10-30% | 18 | 15% | 44% |
| 30-50% | 14 | 38% | 57% |
| 50-70% | 18 | 57% | 50% |
| 70-90% | 7 | 78% | 71% |
| 90-100% | 2 | 97% | 100% |
