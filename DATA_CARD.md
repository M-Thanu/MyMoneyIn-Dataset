# Sri Lankan Unit Trust & Macroeconomic Dataset (2024–2026)

MyMoneyIn is a CM3720 Machine Learning research project. This dataset aligns monthly Sri Lankan unit trust observations with domestic macroeconomic indicators and equity benchmark figures. It supports reproducible studies of whether fund and macroeconomic information observed in month t helps forecast subsequent changes in net asset value (NAV) per unit and identify downside events. It is intended for teaching, exploratory analysis and time-aware model evaluation.

Local inflation, Treasury bill yields, policy rates, exchange rates and equity benchmarks give Sri Lankan unit trust analysis a domestic economic context. The coverage reflects the included publications and extraction rules. Fund keys identify normalized names and should not be counted as verified legal entities or currently active funds.

## Sources and preparation

The fund and benchmark data come from [UTASL monthly performance reports](https://www.utasl.lk/performance-reports/). Inflation, Treasury bill yields and exchange rates come from [CBSL Monthly Economic Indicators](https://www.cbsl.gov.lk/statistics/economic-indicators/monthly-indicators), with policy rates drawn from [CBSL Monetary Sector statistical tables](https://www.cbsl.gov.lk/en/statistics/statistical-tables/monetary-sector) and the applicable monthly report. See [source references](SOURCE_REFERENCES.md) for attribution and reconstruction provenance.

The supplied preparation script extracted PDF tables with layout-preserving text conversion, recorded report filenames and page numbers, produced month-end dates, and normalized fund names. It excluded ambiguous duplicate fund-month keys, explicitly USD-labelled series and non-positive NAV per unit from the modelling panel. Fund and market rows were aligned by exact calendar month. The final integrated archive additionally joins CBSL series by month; the supplied script documents the earlier fund and benchmark extraction, and the integrated archive documentation supplies the later macro integration rules. The dataset records 2,750 raw extracted fund records in its manifest. The raw source-line extracts and source documents are outside this package.

## Files and verified coverage

| File | Rows × columns | Distinct fund keys | Observation period |
| --- | ---: | ---: | --- |
| `integrated_fund_panel.csv` | 2,717 × 48 | 98 | Jan 2024–Oct 2026, 33 months |
| `InvestSense_ML_Dataset.csv` | 1,998 × 48 | 95 | Apr 2024–Aug 2026, 25 months |
| `training_table.csv` | 1,923 × 33 | 95 | Apr 2024–Aug 2026, 24 months |
| `macroeconomic_indicators.csv` | 46 × 21 | — | Jan 2023–Oct 2026, 46 months |
| `market_benchmarks.csv` | 66 × 6 | — | Jan 2024–Oct 2026, 33 months and two indices |
| `source_manifest.csv` | 33 × 5 | — | Jan 2024–Oct 2026, 33 reports |
| `model_features.csv` | 28 × 1 | — | Ordered predictor list |

The integrated panel contains observations with and without available outcomes. The labelled extract requires a usable regression outcome and three-month NAV change. The notebook reads the training table for the 28 predictors, both binary labels and split fields. It reads the continuous outcome from the labelled extract and joins on the exact `date` and `fund_key`. This verified one-to-one join yields **1,923 rows and 34 columns** before splitting. The joined table can be recreated from the two unchanged files.

```python
import pandas as pd

rows = pd.read_csv("training_table.csv", parse_dates=["date", "target_end_date"])
labels = pd.read_csv("InvestSense_ML_Dataset.csv", parse_dates=["date"])
keys = ["date", "fund_key"]
model_ready = (
    rows.merge(labels[keys + ["target_return_pct"]], on=keys, validate="one_to_one")
    .sort_values(keys)
    .reset_index(drop=True)
)
features = pd.read_csv("model_features.csv")["feature"].tolist()
X = model_ready[features]
y_regression = model_ready["target_return_pct"]
y_classification = model_ready["risk_label_2pct"]
```

The [data dictionary](DATA_DICTIONARY.md) gives the logical type, unit, role, and file membership for every column. Blank CSV cells represent missing values. The [validation report](VALIDATION_REPORT.md) lists per-column blank counts, duplicate checks and source hashes.

## Features and targets

Fund features include category, manager, contemporaneous NAV and holders, and exact-calendar-month 1-, 3- and 6-month NAV lags. Trailing changes use `100 × (NAV_t / NAV_(t−k) − 1)`. Indices use reported year-to-date benchmark changes. CCPI, core CCPI and USD/LKR monthly changes use the previous calendar month. The policy proxy uses the corridor midpoint in the historical SDFR/SLFR regime and the Overnight Policy Rate (OPR) when available. The regime flag records the November 2024 transition.

- **Regression** uses `target_return_pct = 100 × (NAV_(t+2) / NAV_(t+1) − 1)`, evaluated from NAV per unit at the two future month-ends. A missing outcome indicates at least one required future NAV is unavailable.
- **Classification** uses `risk_label_2pct`, equal to 1 when the regression target is at or below −2% and 0 otherwise for labelled rows. `risk_label_5pct` records the separate exploratory −5% threshold. The final model used the −2% label. `target_end_date` is the end of month t+2, including in unlabelled rows.

The model-ready data contain **174 positives and 1,749 negatives (9.05% positive)** at −2%, and 56 positives and 1,867 negatives at −5%. The integrated panel contains 358 rows without either label. Nested fund observations share the same macro inputs each month, so the count of fund-month rows overstates the number of independent economic periods.

## Missing data and reconstructed observations

The fund panel lacks January 2025. Partial fund history and gaps leave some lag features blank. The training table has 1,133 missing cells, including 350 each for six-month NAV lag and six-month change, and 43 for holder counts. Source fund flow fields are sparsely populated. OPR is missing before November 2024.

The August 2025 macro row was recovered from prior-year comparisons in a later CBSL report and is marked `macro_reconstructed_later=1`. Its headline and core year-on-year inflation values were calculated using rounded indices and flagged `inflation_yoy_derived=1`. It appears in 83 fund-month rows in the full panel and 75 in the labelled extract. The workbook/PDF-based policy inputs have their own `policy_source` field. The training table excludes August 2025 and blanks the three September 2025 macro month-on-month features affected by reconstructed August observations. Those September values remain in the broader historical tables. Do not import them into the model-ready predictors.

## Temporal leakage and evaluation

Use the ordered 28-feature allowlist. Exclude **`future_nav_1m`, `future_nav_2m`, `target_return_pct`, `risk_label_2pct`, `risk_label_5pct` and `target_end_date`** from predictors. Use the target and date fields only for labels, outcome validation and time splits. Identifiers, report names, reconstruction flags, flows and other fields outside the allowlist were excluded from the final model.

The notebook holds out May–August 2026 (340 rows, 65 positive events), fits on 1,415 rows through February 2026 (100 events), and purges all 168 March–April 2026 rows because their outcome windows reach the test period. Training outcomes end before the first held-out observation. Apply the same cutoff principle within validation folds. Fit preprocessing and any resampling exclusively on training folds, and avoid random row splits on this panel.

## Limitations and permitted use

The extracts have limited time coverage, uneven reporting and unverified matching of fund renames. PDF extraction, currency inference, revisions and publication dates require source review. Month-end timestamps describe the reference period and do not establish the date on which data became available. The one-month forecast buffer alone cannot establish a point-in-time backtest. NAV changes do not establish dividend-adjusted total return or intra-month drawdown. Use the package for academic and research purposes and evaluate corrections against the original publications.

Credit UTASL and CBSL for the underlying published figures and MyMoneyIn for integration and modelling features. See [data availability](DATA_AVAILABILITY.md) for permissions and licensing.
