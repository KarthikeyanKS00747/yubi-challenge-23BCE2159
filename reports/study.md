# Multi-seed coverage study (seeds 1-10, nominal 90%)

Coverage is pooled over seeds; the snapshot-level spread shows how much one snapshot can deviate (errors within a snapshot share the market-level draw, so bonds are not independent).

| scenario | class | bonds | pooled coverage | min..max per seed | MAE model bp | MAE matrix bp | width bp |
|---|---|---:|---:|---|---:|---:|---:|
| base | OWN | 10054 | 90.9% | 86..93% | 4.1 | 27.4 | 17.7 |
| base | ISSUER | 1364 | 90.5% | 87..95% | 6.0 | 31.9 | 25.2 |
| base | NONE | 674 | 91.2% | 78..100% | 23.8 | 32.1 | 110.0 |
| base | ALL | 12092 | 90.9% | 87..93% | 5.4 | 28.2 | 23.7 |
| sparse | OWN | 6760 | 88.9% | 74..97% | 5.5 | 27.4 | 23.3 |
| sparse | ISSUER | 4552 | 89.5% | 69..98% | 7.1 | 31.4 | 31.4 |
| sparse | NONE | 780 | 87.2% | 71..100% | 26.0 | 33.9 | 110.8 |
| sparse | ALL | 12092 | 89.0% | 73..97% | 7.5 | 29.3 | 32.0 |
| spread_shock | OWN | 10054 | 89.5% | 81..95% | 4.6 | 35.6 | 19.1 |
| spread_shock | ISSUER | 1364 | 94.6% | 90..99% | 6.2 | 44.1 | 31.4 |
| spread_shock | NONE | 674 | 90.5% | 75..100% | 23.9 | 41.5 | 112.8 |
| spread_shock | ALL | 12092 | 90.2% | 82..95% | 5.8 | 36.9 | 25.7 |
| rate_shock | OWN | 10054 | 91.0% | 86..93% | 4.1 | 27.4 | 17.8 |
| rate_shock | ISSUER | 1364 | 90.5% | 87..95% | 6.0 | 31.9 | 25.2 |
| rate_shock | NONE | 674 | 91.2% | 78..100% | 23.8 | 32.1 | 110.0 |
| rate_shock | ALL | 12092 | 91.0% | 87..93% | 5.4 | 28.2 | 23.8 |
| fat_finger | OWN | 10041 | 87.9% | 76..94% | 5.0 | 27.4 | 19.9 |
| fat_finger | ISSUER | 1377 | 88.2% | 78..94% | 6.3 | 31.8 | 25.4 |
| fat_finger | NONE | 674 | 90.7% | 76..100% | 23.9 | 32.2 | 108.8 |
| fat_finger | ALL | 12092 | 88.1% | 76..94% | 6.2 | 28.2 | 25.5 |
| dark_issuers | OWN | 7740 | 87.5% | 82..93% | 4.2 | 26.7 | 16.5 |
| dark_issuers | ISSUER | 1095 | 88.5% | 81..93% | 5.9 | 32.5 | 23.9 |
| dark_issuers | NONE | 3257 | 90.9% | 83..97% | 26.9 | 32.5 | 112.9 |
| dark_issuers | ALL | 12092 | 88.5% | 84..92% | 10.4 | 28.8 | 43.1 |
| noisy | OWN | 10054 | 90.0% | 77..100% | 5.6 | 27.8 | 25.3 |
| noisy | ISSUER | 1364 | 90.7% | 84..96% | 6.9 | 32.3 | 29.8 |
| noisy | NONE | 674 | 89.9% | 73..100% | 23.8 | 32.5 | 108.0 |
| noisy | ALL | 12092 | 90.1% | 77..98% | 6.7 | 28.5 | 30.4 |
