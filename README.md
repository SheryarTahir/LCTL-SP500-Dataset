# LCTL S&P 500 data set (2011-05-02 to 2026-11-06)

Daily data used in the article *LCTL: A Leakage-Controlled Temporal Learning Algorithm for Directional
Prediction and Trading on the S&P 500*.

| File | Rows | Period | Use in the article |
|---|---|---|---|
| `merged_data_with_vix_2.csv` | 3,546 | 2011-05-02 to 2025-06-05 | training, validation and test blocks |
| `merged_data_with_vix_2026.csv` | 3,904 | 2011-05-02 to 2026-11-06 | adds the 358-day forward block (2025-06-06 to 2026-11-06) |

The first 3,546 rows of `merged_data_with_vix_2026.csv` are identical to `merged_data_with_vix_2.csv`.

## Columns

| Column | Description | Source |
|---|---|---|
| `date` | trading day (YYYY-MM-DD) | — |
| `VIX` | mean of the daily open, high, low and close of the Cboe Volatility Index | Cboe historical data |
| `PRICE` | S&P 500 index close | SqueezeMetrics `DIX.csv` |
| `DIX` | Dark Index | SqueezeMetrics `DIX.csv` |
| `GEX` | Gamma Exposure (US dollars) | SqueezeMetrics `DIX.csv` |

Sources: https://squeezemetrics.com/monitor/dix and https://www.cboe.com/tradable-products/vix/vix-historical-data/.
The index close agrees with the FRED series SP500 (https://fred.stlouisfed.org/series/SP500) to the cent on 88.6%
of the 2,497 common dates and never differs by more than 1.1 index points.

## Chronological split used in the article

Training rows 0–2,126 (2011-05-02 to 2019-10-11), validation rows 2,127–2,835 (2019-10-14 to 2022-08-05),
test rows 2,836–3,545 (2022-08-08 to 2025-06-05), forward rows 3,546–3,903 (2025-06-06 to 2026-11-06).

## Terms of use

The files are shared for research reproducibility. DIX, GEX and the index close are published by SqueezeMetrics and
VIX by Cboe; users must respect the terms of these providers.
