# Illiquid bond valuation: scenario report (yubival 1.0.0)

Nominal coverage 90%. Truth = simulator fair value. MAE in bp of Z-spread; widths of the fair-value interval.

| scenario | class | n | coverage 90% | width bp | width price | MAE model | MAE matrix | MAE last print | interval score |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| base | OWN | 995 | 92.8% | 17.8 | 0.95 | 4.0 | 31.2 | 9.9 | 21.6 |
| base | ISSUER | 140 | 95.0% | 28.1 | 1.56 | 5.9 | 37.4 | 37.4 | 30.7 |
| base | NONE | 68 | 100.0% | 107.1 | 5.37 | 13.3 | 29.0 | 29.0 | 107.1 |
| base | ALL | 1203 | 93.4% | 24.1 | 1.27 | 4.8 | 31.8 | 14.1 | 27.5 |
| sparse | OWN | 660 | 96.4% | 25.6 | 1.36 | 4.8 | 31.2 | 11.3 | 27.0 |
| sparse | ISSUER | 468 | 93.8% | 31.6 | 1.70 | 6.9 | 33.3 | 33.3 | 35.2 |
| sparse | NONE | 75 | 94.7% | 92.9 | 4.72 | 16.2 | 30.3 | 30.3 | 95.5 |
| sparse | ALL | 1203 | 95.3% | 32.2 | 1.70 | 6.4 | 31.9 | 21.0 | 34.5 |
| spread_shock | OWN | 995 | 95.0% | 19.8 | 1.05 | 4.0 | 37.9 | 24.2 | 22.4 |
| spread_shock | ISSUER | 140 | 94.3% | 29.3 | 1.62 | 6.0 | 47.2 | 47.2 | 31.9 |
| spread_shock | NONE | 68 | 100.0% | 105.0 | 5.26 | 13.4 | 46.0 | 46.0 | 105.0 |
| spread_shock | ALL | 1203 | 95.2% | 25.7 | 1.36 | 4.8 | 39.5 | 28.1 | 28.2 |
| rate_shock | OWN | 995 | 92.7% | 17.8 | 0.87 | 4.0 | 31.2 | 9.9 | 21.5 |
| rate_shock | ISSUER | 140 | 95.0% | 28.1 | 1.44 | 5.9 | 37.4 | 37.4 | 30.7 |
| rate_shock | NONE | 68 | 100.0% | 107.0 | 4.97 | 13.3 | 29.0 | 29.0 | 107.0 |
| rate_shock | ALL | 1203 | 93.3% | 24.0 | 1.17 | 4.8 | 31.8 | 14.1 | 27.4 |
| fat_finger | OWN | 994 | 90.8% | 19.8 | 1.05 | 4.6 | 31.2 | 10.7 | 25.2 |
| fat_finger | ISSUER | 141 | 92.9% | 29.6 | 1.62 | 6.6 | 37.5 | 37.5 | 33.3 |
| fat_finger | NONE | 68 | 97.1% | 97.4 | 4.87 | 13.1 | 29.6 | 29.6 | 97.5 |
| fat_finger | ALL | 1203 | 91.4% | 25.3 | 1.33 | 5.4 | 31.8 | 14.9 | 30.2 |
| dark_issuers | OWN | 777 | 84.8% | 15.3 | 0.81 | 4.0 | 30.3 | 9.6 | 21.6 |
| dark_issuers | ISSUER | 108 | 89.8% | 23.2 | 1.29 | 5.8 | 37.8 | 37.8 | 28.5 |
| dark_issuers | NONE | 318 | 90.6% | 111.7 | 5.90 | 26.2 | 36.2 | 36.2 | 133.5 |
| dark_issuers | ALL | 1203 | 86.8% | 41.5 | 2.20 | 10.0 | 32.5 | 19.2 | 51.8 |
| noisy | OWN | 995 | 91.4% | 24.1 | 1.28 | 5.5 | 31.6 | 16.7 | 29.2 |
| noisy | ISSUER | 140 | 95.7% | 34.6 | 1.92 | 7.4 | 38.0 | 38.0 | 38.0 |
| noisy | NONE | 68 | 100.0% | 106.5 | 5.33 | 13.3 | 29.5 | 29.5 | 106.5 |
| noisy | ALL | 1203 | 92.4% | 30.0 | 1.58 | 6.2 | 32.3 | 19.9 | 34.6 |

## Calibration curve (ALL bonds): nominal vs. empirical coverage

| scenario | 50% | 80% | 90% | 95% |
|---|---:|---:|---:|---:|
| base | 55.3% | 84.8% | 93.4% | 96.2% |
| sparse | 58.6% | 87.4% | 95.3% | 98.3% |
| spread_shock | 58.8% | 88.1% | 95.2% | 97.6% |
| rate_shock | 55.1% | 84.7% | 93.3% | 96.2% |
| fat_finger | 54.4% | 83.5% | 91.4% | 95.4% |
| dark_issuers | 50.1% | 76.3% | 86.8% | 93.2% |
| noisy | 55.0% | 84.4% | 92.4% | 96.4% |

## Fitted market state per scenario

| scenario | prints | screened | noise a+b/sqrt(size/100) bp | tail dof | drift bp2/day | tau issuer AAA/A/BBB- bp | tau bond bp | wall s |
|---|---:|---:|---|---:|---:|---|---:|---:|
| base | 4619 | 3 | 3.4 + 11.7 | 11.2 | 0.21 | 17/36/67 | 5.9 | 7.5 |
| sparse | 1371 | 0 | 3.7 + 15.9 | 6.7 | 0.21 | 16/36/68 | 4.7 | 6.2 |
| spread_shock | 4619 | 3 | 3.2 + 12.2 | 11.1 | 0.23 | 17/37/68 | 6.0 | 8.8 |
| rate_shock | 4619 | 3 | 3.4 + 11.7 | 11.2 | 0.21 | 17/36/67 | 5.9 | 7.4 |
| fat_finger | 4619 | 36 | 4.9 + 16.5 | 4.5 | 0.29 | 16/36/67 | 5.3 | 8.2 |
| dark_issuers | 3377 | 0 | 3.5 + 12.7 | 5.8 | 0.03 | 18/36/63 | 5.8 | 7.3 |
| noisy | 4619 | 3 | 6.4 + 24.7 | 10.8 | 0.37 | 16/35/67 | 5.1 | 7.9 |
