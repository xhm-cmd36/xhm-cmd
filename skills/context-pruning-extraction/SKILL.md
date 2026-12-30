---
name: context-pruning-extraction
description: Extract only task-relevant facts, symbols, constraints, and evidence from large logs, files, or conversation histories. Use when context windows are crowded or inputs are noisy.
---

# Context Pruning & Extraction

## Workflow
1. State the exact question or decision the extracted context must support.
2. Discard boilerplate, repeated logs, unrelated modules, and superseded drafts.
3. Preserve verbatim identifiers: file paths, line numbers, error codes, exact quotes, and constraints.
4. Flag any ambiguity, truncation, or missing evidence explicitly instead of filling gaps.
5. Output a compact structured brief (Facts, Relevant Symbols/Lines, Open Questions).
