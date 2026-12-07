# Forecaster scorecard

Generated 2026-12-07T04:32:11+00:00. Lower Brier and log loss are better.

Questions collected: 480. Resolved yes/no: 180. Voided: 3.

## Agreement check (no waiting needed)

On 209 liquid markets, v0 sits on average **8.7 points** from the market price recorded at collection. This catches broken changes; it is not a reason to ship one.

## v0: all resolved questions

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 178 | 0.1621 | 0.482 | |
| v0 (median) | 178 | 0.1738 | 0.517 | +0.0118 (-0.0077 to +0.0312) |
| v0, mean of log-odds | 178 | 0.1747 | 0.520 | +0.0126 (-0.0069 to +0.0322) |
| v0, capped 2-98% | 178 | 0.1738 | 0.518 | +0.0118 (-0.0077 to +0.0312) |
| v0 + Platt scaling (5-fold CV) | 178 | 0.1735 | 0.513 | +0.0114 (-0.0070 to +0.0293) |

### v0: liquid markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 75 | 0.1473 | 0.458 | |
| v0 | 75 | 0.1864 | 0.565 | +0.0392 (+0.0173 to +0.0617) |

### v0: thin markets

| Forecaster | n | Brier | Log loss | Brier minus market (90% CI) |
| --- | --- | --- | --- | --- |
| Market price at collection | 103 | 0.1728 | 0.499 | |
| v0 | 103 | 0.1646 | 0.483 | -0.0082 (-0.0379 to +0.0206) |

### v0: calibration

| Forecast range | n | Avg forecast | Actually happened |
| --- | --- | --- | --- |
| 0-10% | 50 | 5% | 8% |
| 10-30% | 45 | 17% | 29% |
| 30-50% | 30 | 38% | 50% |
| 50-70% | 32 | 58% | 44% |
| 70-90% | 13 | 79% | 85% |
| 90-100% | 8 | 96% | 100% |
