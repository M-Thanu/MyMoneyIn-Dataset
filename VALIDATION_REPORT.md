# Validation report

The seven CSV copies match the workspace files and corresponding source archive members byte for byte. Logical column types follow the dictionary. Blank counts treat empty CSV cells as missing.

| CSV | Rows | Columns | Unique fund keys | Observation range | Months | Blank cells | Duplicate rows | Duplicate logical keys |
| --- | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: |
| integrated_fund_panel.csv | 2,717 | 48 | 98 | 2024-01-31 to 2026-10-31 | 33 | 11,721 | 0 | 0 |
| InvestSense_ML_Dataset.csv | 1,998 | 48 | 95 | 2024-04-30 to 2026-08-31 | 25 | 6,735 | 0 | 0 |
| training_table.csv | 1,923 | 33 | 95 | 2024-04-30 to 2026-08-31 | 24 | 1,133 | 0 | 0 |
| macroeconomic_indicators.csv | 46 | 21 | N/A | 2023-01-31 to 2026-10-31 | 46 | 25 | 0 | 0 |
| market_benchmarks.csv | 66 | 6 | N/A | 2024-01-31 to 2026-10-31 | 33 | 0 | 0 | 0 |
| source_manifest.csv | 33 | 5 | N/A | 2024-01-31 to 2026-10-31 | 33 | 0 | 0 | 0 |
| model_features.csv | 28 | 1 | N/A | N/A | N/A | 0 | 0 | 0 |

Logical keys are fund key and month for the three fund files, month for macro and the source manifest, month and benchmark for market observations, and feature name for the predictor list. All observation dates are calendar month-end.

## Final notebook input and labels

Validated the one-to-one merge (1,923 rows by 34 columns), both thresholds against the regression target, future NAV arithmetic, outcome dates, historical reconstruction rules, and the predictor list against the exported metadata.

| Partition | Rows | Positive at -2% | Negative at -2% | Positive share |
| --- | ---: | ---: | ---: | ---: |
| All model-ready rows | 1,923 | 174 | 1,749 | 9.05% |
| Fitted training rows | 1,415 | 100 | 1,315 | 7.07% |
| Held-out rows | 340 | 65 | 275 | 19.12% |
| Purged rows | 168 | 9 | 159 | 5.36% |

## Blank counts by column

Only columns with at least one blank cell are listed. Other fields have zero blank cells.

### integrated_fund_panel.csv

| Column | Blank cells |
| --- | ---: |
| unit_holders | 60 |
| inflows | 2,315 |
| outflows | 2,318 |
| net_flow | 2,311 |
| nav_lag_1m | 179 |
| return_1m_pct | 179 |
| nav_lag_3m | 372 |
| return_3m_pct | 372 |
| nav_lag_6m | 654 |
| return_6m_pct | 654 |
| future_nav_1m | 179 |
| future_nav_2m | 277 |
| target_return_pct | 358 |
| risk_label_5pct | 358 |
| risk_label_2pct | 358 |
| opr_pct | 777 |

### InvestSense_ML_Dataset.csv

| Column | Blank cells |
| --- | ---: |
| unit_holders | 45 |
| inflows | 1,764 |
| outflows | 1,765 |
| net_flow | 1,761 |
| nav_lag_1m | 81 |
| return_1m_pct | 81 |
| nav_lag_6m | 351 |
| return_6m_pct | 351 |
| opr_pct | 536 |

### training_table.csv

| Column | Blank cells |
| --- | ---: |
| unit_holders | 43 |
| nav_lag_1m | 81 |
| return_1m_pct | 81 |
| nav_lag_6m | 350 |
| return_6m_pct | 350 |
| ccpi_index_mom_pct | 76 |
| core_ccpi_index_mom_pct | 76 |
| usd_lkr_avg_mom_pct | 76 |

### macroeconomic_indicators.csv

| Column | Blank cells |
| --- | ---: |
| opr_pct | 22 |
| ccpi_index_mom_pct | 1 |
| core_ccpi_index_mom_pct | 1 |
| usd_lkr_avg_mom_pct | 1 |

### market_benchmarks.csv

No blank cells.

### source_manifest.csv

No blank cells.

### model_features.csv

No blank cells.

## SHA-256 fingerprints

| CSV | SHA-256 |
| --- | --- |
| integrated_fund_panel.csv | `5e0ec3d7d9e63e3a1641986107e07cc05c9b6843dfec8f949cfb4182e8eafb54` |
| InvestSense_ML_Dataset.csv | `52a240e4dd3154c1f77b249d03581ab0fc4a8b3476fbc3300bc50cd6408fdf09` |
| training_table.csv | `aad98297b305aaad700b79faf59805653391f670f8172a111b0f8d327ac5306c` |
| macroeconomic_indicators.csv | `e24af4f87e9545161a3d84f5f348627d05478461529aa0f97d4f8db50a2b8575` |
| market_benchmarks.csv | `67b08f67f68277fec2eac8d751546bb22747533e83e57d8f21bf8bc0b440d25c` |
| source_manifest.csv | `027f1b854f363ec727c65bfde06c4f851422b5b7b6d4c413d1d88b013fe3bd37` |
| model_features.csv | `e1d3e44e8aa01d144bd380a02e418999a47fccbf0d284a908acc0634de170e25` |

## Reconstruction verification

- The integrated panel, labelled extract, training table, macroeconomic table and feature list were rebuilt using the archived raw fund and benchmark extracts and standardized macro observations. Values, missingness and column order matched the archived release with floating-point tolerance of 1e-10.
- The original reports were sampled through publisher pages. A complete raw PDF and workbook rebuild could not be verified because the original source collection and reviewed CBSL selectors were unavailable.
- The supplied research notebook contains source code without saved cell execution outputs. The notebook merge and temporal split were reproduced directly from the data.
