---
name: evidence-and-citation-check
description: Audit claims, statistics, quotes, and citations against primary sources to prevent hallucinations and misattribution. Use when verifying reports, research briefs, or academic drafts.
---

# Evidence & Citation Check

## Workflow
1. Extract every factual claim, statistic, date, quote, and named source from the draft.
2. Check each claim directly against its cited source (or mark `Unverified` if inaccessible).
3. Classify status: `Supported`, `Partially Supported`, `Contradicted`, `Outdated`, or `Unverified`.
4. Check for distorted scope, cherry-picking, missing units/denominators, or secondary-source citation chains.
5. Return a structured audit table plus exact corrected wording where needed.
