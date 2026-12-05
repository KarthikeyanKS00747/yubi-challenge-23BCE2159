# Real-data walk-forward backtest (NSE CBM bhavcopy + GSEC settlement reports + CBM security master)

Window 2026-09-01 to 2026-12-02 (62 trading days). 9780 of 42721 prints have a term sheet in the NSE master. Each test day t: model sees prints before t, predicts day-t prints. Nominal 90%.

| class | prints | next-print coverage | median band bp | MAE model | MAE last print | MAE matrix |
|---|---:|---:|---:|---:|---:|---:|
| OWN | 1617 | 97.3% | 335 | 23.9 | 25.1 | 120.5 |
| ISSUER | 75 | 94.7% | 302 | 79.1 | 109.8 | 109.8 |
| NONE | 6 | 66.7% | 547 | 214.2 | 207.8 | 207.8 |
| ALL | 1698 | 97.1% | 334 | 27.0 | 29.5 | 120.4 |

Own-print bonds by age of their last print (the band does not yet condition on age):

| last print | prints | coverage | MAE model | MAE last print |
|---|---:|---:|---:|---:|
| 1-2 days | 1182 | 98.1% | 19.5 | 20.3 |
| 3-9 days | 259 | 96.9% | 27.3 | 30.8 |
| 10+ days | 176 | 92.6% | 48.5 | 49.2 |

| test day | bonds valued | prints scored | coverage | MAE model | MAE last print |
|---|---:|---:|---:|---:|---:|
| 2026-11-18 | 885 | 193 | 90.7% | 21.4 | 22.5 |
| 2026-11-19 | 895 | 150 | 100.0% | 22.6 | 23.7 |
| 2026-11-20 | 900 | 167 | 100.0% | 33.5 | 38.7 |
| 2026-11-23 | 903 | 155 | 100.0% | 22.2 | 28.4 |
| 2026-11-25 | 914 | 194 | 99.5% | 32.0 | 39.4 |
| 2026-11-26 | 920 | 183 | 97.3% | 40.9 | 37.1 |
| 2026-11-27 | 924 | 147 | 98.0% | 20.1 | 26.4 |
| 2026-11-30 | 928 | 166 | 97.6% | 22.0 | 26.2 |
| 2026-12-01 | 941 | 165 | 93.3% | 27.7 | 29.0 |
| 2026-12-02 | 945 | 178 | 96.1% | 25.4 | 21.7 |

Limitations: NSE publishes no ratings (one placeholder rating for all bonds) and no issue sizes.
