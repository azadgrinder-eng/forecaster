# Forecaster scorecard

Generated 2026-12-01T05:02:25+00:00. Lower Brier and log loss are better.

Questions collected: 390. Resolved yes/no: 103. Voided: 2.

## Agreement check (no waiting needed)

On 186 liquid markets, v0 sits on average **9.1 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 103 | 0.1864 | 0.547 | |
| v0 (median) | 103 | 0.2014 | 0.591 | +0.0150 (-0.0081 to +0.0385) |
| v0, mean of log-odds | 103 | 0.2019 | 0.593 | +0.0156 (-0.0077 to +0.0390) |
| v0, capped 2-98% | 103 | 0.2014 | 0.591 | +0.0150 (-0.0081 to +0.0385) |
| v0 + Platt scaling (5-fold CV) | 103 | 0.1993 | 0.579 | +0.0129 (-0.0079 to +0.0332) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 40 | 0.1883 | 0.572 | |
| v0 | 40 | 0.2200 | 0.661 | +0.0317 (+0.0047 to +0.0609) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 63 | 0.1851 | 0.530 | |
| v0 | 63 | 0.1896 | 0.546 | +0.0044 (-0.0279 to +0.0379) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 26 | 4% | 12% |
| 10-30% | 26 | 16% | 38% |
| 30-50% | 16 | 39% | 56% |
| 50-70% | 20 | 57% | 45% |
| 70-90% | 9 | 78% | 78% |
| 90-100% | 6 | 95% | 100% |
