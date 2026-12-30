---
name: spreadsheet-master
description: Build clean, auditable, formula-driven spreadsheets (Excel/Google Sheets) with clear structure and error-free modeling. Use for budgets, trackers, forecasts, and data models.
---

# Spreadsheet Master

## Best Practices
1. Separate tabs/sections clearly: `Inputs` (hardcoded assumptions), `Calculations` (formulas only), `Outputs/Summary`.
2. Use dynamic formulas (`SUMIFS`, `INDEX/MATCH`/`XLOOKUP`, `IFERROR` judiciously) — never hardcode derived totals.
3. Include sanity/reconciliation check rows (e.g., totals match, balance check = 0).
4. Format consistently: currency/percent/date formats, clear units in headers, frozen headers, data validation dropdowns.
