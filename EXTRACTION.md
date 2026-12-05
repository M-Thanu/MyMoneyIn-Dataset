# Source extraction and reconstruction

## UTASL

Place the reviewed source PDFs in the directory passed as `--reports`. The extractor uses Poppler layout text and the supplied historical parser’s category markers, spacing rules and benchmark names. It preserves source lines locally for review and captures PDF pages. Check wrapped fund names, missing cells, currency labels and incomplete reports against the original figures before using new extracts. One report per observation month is expected. Duplicate fund-month keys are excluded during panel construction. Report layouts and older scans may need manual extraction.

## CBSL

The layout of the Monthly Economic Indicators PDFs changes across issues. The CBSL extractor reads a **reviewed local selection file** that identifies the appropriate page or worksheet cell, observation month, and vintage for each metric. A historical file of exact per-cell selectors and the complete original PDF and workbook collection were unavailable in the project. The extractor can run once those selections are reviewed. The standardized macro CSV from the archive is the verified input for reconstructing this release.

The selection JSON is a list of records. Each record requires:

| Key | Value |
| --- | --- |
| `date` | Reference month-end in ISO format |
| `macro_source_pdf` | Filename of the local MEI report |
| `policy_source` | Actual workbook filename for sheet-based policy fields or `MEI PDF` for report-based policy fields |
| `inflation_yoy_derived` | `1` if year-over-year inflation is calculated from rounded indices, otherwise `0` |
| `macro_reconstructed_later` | `1` for a row recovered from a later publication, otherwise `0` |
| `fields` | One selection for each metric listed below |

Each selector is a PDF object with `pattern` containing a single named capture group `(?P<value>...)`, optional one-based `page`, and optional `file` for a different PDF in the local directory. A workbook selector has `file`, `sheet` and `cell`. An optional `scale` converts raw fractional rates to percentages when needed. Use JSON `null` for a reviewed missing field. The extractor fails if a PDF pattern has zero or multiple matches or if a selected workbook cell has no cached value.

Specify `ccpi_index`, `ccpi_yoy_pct`, `core_ccpi_index`, `core_ccpi_yoy_pct`, `tbill_91d_pct`, `tbill_182d_pct`, `tbill_364d_pct`, `sdfr_pct`, `slfr_pct`, `usd_lkr_avg`, and `opr_pct`. For August 2025, select the August 2025 comparison columns in the August 2026 report and set both flags. The builder derives year-over-year inflation from the rounded indices in that case and excludes the reconstructed month and dependent September changes from the training features.

Keep local selection files and source reports outside this repository. Reconfirm the source vintage if new downloads differ from archived values. The verified rebuild compared five generated tables field by field within a numerical tolerance of 1e-10. The original release CSVs are kept separately with their original serialization.
