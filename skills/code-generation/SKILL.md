---
name: code-generation
description: Generate clean, idiomatic, minimal code that follows existing repository conventions. Use when implementing features, utilities, endpoints, or modules from a clear spec or request.
---

# Code Generation

## Workflow
1. Read neighboring files to match naming, error handling, typing, logging, and directory conventions.
2. Design the smallest complete change that fulfills the requirement without unrelated refactors.
3. Reuse existing helpers, types, and libraries before introducing new dependencies.
4. Write clear boundary validation and explicit error messages; avoid silent fallbacks.
5. Verify with formatter, linter, typecheck, and targeted tests after editing.

## Guardrails
- No dead code, placeholder stubs, or hardcoded secrets.
- Keep functions cohesive and easy to read without over-fragmenting trivial logic.
