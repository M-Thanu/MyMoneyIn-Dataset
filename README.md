# MyMoneyIn Dataset

**Sri Lankan Unit Trust & Macroeconomic Dataset (2024–2026)**

MyMoneyIn aligns monthly Sri Lankan unit trust observations with domestic economic indicators and equity benchmarks. The CM3720 Machine Learning project uses this panel to study future changes in net asset value (NAV) per unit and downside events. This repository documents the data and provides scripts for reconstruction from local inputs.

## Verified release

| File | Rows × columns | Fund keys | Observation period |
| --- | ---: | ---: | --- |
| `integrated_fund_panel.csv` | 2,717 × 48 | 98 | Jan 2024–Oct 2026 |
| `InvestSense_ML_Dataset.csv` | 1,998 × 48 | 95 | Apr 2024–Aug 2026 |
| `training_table.csv` | 1,923 × 33 | 95 | Apr 2024–Aug 2026 |
| `macroeconomic_indicators.csv` | 46 × 21 | — | Jan 2023–Oct 2026 |
| `market_benchmarks.csv` | 66 × 6 | — | Jan 2024–Oct 2026 |
| `source_manifest.csv` | 33 × 5 | — | Jan 2024–Oct 2026 |
| `model_features.csv` | 28 × 1 | — | Ordered predictor list |

The integrated table includes all eligible observations, even when future outcomes are missing. The labelled extract requires a known outcome and a three-month NAV change. The training export contains the predictor allowlist and binary labels. Join it to `target_return_pct` from the labelled extract on `date` and `fund_key` for the notebook’s 1,923 × 34 input. The [data card](DATA_CARD.md) includes the join and split rules. The raw UTASL extraction has 2,750 records and is used as a local build input.

The regression target measures NAV per unit change between month-end t+1 and month-end t+2. The classification target flags a change at or below −2%. The model-ready input has 174 positives out of 1,923 rows. The −5% flag is retained as an exploratory alternative.

## Reconstruct locally

Use Python 3.12 and install [Poppler](https://poppler.freedesktop.org/) with `pdftotext` on your PATH for PDF extraction.

```powershell
python -m venv .venv
.venv/Scripts/python -m pip install -r requirements.txt
```

Use these commands from the repository root. Place source inputs in a separate authorized local directory. Here, `../local-data` is an example path.

```powershell
.venv/Scripts/python scripts/extract_utasl.py --reports ../local-data/utasl --out ../local-data/extracted
.venv/Scripts/python scripts/extract_cbsl.py --selection ../local-data/cbsl-selection.json --pdfs ../local-data/cbsl --workbooks ../local-data/cbsl --output ../local-data/cbsl-reviewed.csv
.venv/Scripts/python scripts/build_dataset.py --funds ../local-data/extracted/fund_performance.csv --benchmarks ../local-data/extracted/market_benchmarks.csv --macro ../local-data/cbsl-reviewed.csv --out ../local-data/rebuilt
.venv/Scripts/python scripts/validate_dataset.py --data ../local-data/release --compare ../local-data/rebuilt
```

For the verified rebuild, supply the archived `fund_performance.csv`, `market_benchmarks.csv`, and `macroeconomic_indicators.csv` directly to the builder. The builder recomputes features and writes the panel, labelled and training tables, enriched macro table and feature allowlist. The two extraction scripts write the source manifest and benchmark tables at the extraction stage. The validator’s `--data` points to the seven original release CSVs, and `--compare` compares the five builder outputs. Use a new output directory to preserve originals. See the [extraction guide](EXTRACTION.md) for manual source review and the CBSL selection schema.

## Documentation and data access

- [Data card](DATA_CARD.md) describes scope, preparation, targets, missingness and leakage.
- [Data dictionary](DATA_DICTIONARY.md) describes each field, its type, unit and role.
- [Source references](SOURCE_REFERENCES.md) lists provider URLs and traceability.
- [Validation report](VALIDATION_REPORT.md) records dimensions, missing cells and release checks.
- [Data availability](DATA_AVAILABILITY.md) describes access, redistribution and assessment status.
