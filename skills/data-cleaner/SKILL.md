---
name: data-cleaner
description: Audit, clean, normalize, and validate tabular or JSON datasets reproducibly. Use when preparing raw CSV/Excel/Parquet/JSON data for analysis, BI, or ML.
---

# Data Cleaner

## Workflow
1. Profile raw data first: row count, column types, missingness, duplicates, outliers, and encoding issues.
2. Define explicit cleaning rules (deduplication keys, imputation vs. drop, date/timezone/unit normalization, string trimming/casing).
3. Keep raw input immutable; write cleaning as a reproducible script outputting a new cleaned artifact.
4. Run post-clean assertions (row-count deltas, uniqueness, range checks, null thresholds).
5. Emit a concise data-quality report listing every transformation and dropped/imputed count.
