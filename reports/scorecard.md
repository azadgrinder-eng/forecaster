# Forecaster scorecard

Generated 2027-01-02T04:29:47+00:00. Lower Brier and log loss are better.

Questions collected: 870. Resolved yes/no: 607. Voided: 5.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 391 | 0.1263 | 0.394 | |
| v0 (median) | 391 | 0.1249 | 0.388 | -0.0014 (-0.0135 to +0.0106) |
| v0, mean of log-odds | 391 | 0.1251 | 0.389 | -0.0012 (-0.0134 to +0.0110) |
| v0, capped 2-98% | 391 | 0.1249 | 0.389 | -0.0014 (-0.0135 to +0.0107) |
| v0 + Platt scaling (5-fold CV) | 391 | 0.1252 | 0.389 | -0.0012 (-0.0131 to +0.0108) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 188 | 0.1170 | 0.374 | |
| v0 | 188 | 0.1352 | 0.422 | +0.0182 (+0.0035 to +0.0327) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 203 | 0.1350 | 0.412 | |
| v0 | 203 | 0.1154 | 0.357 | -0.0196 (-0.0392 to -0.0016) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 167 | 4% | 4% |
| 10-30% | 90 | 18% | 24% |
| 30-50% | 44 | 38% | 39% |
| 50-70% | 42 | 57% | 45% |
| 70-90% | 32 | 80% | 81% |
| 90-100% | 16 | 95% | 100% |
