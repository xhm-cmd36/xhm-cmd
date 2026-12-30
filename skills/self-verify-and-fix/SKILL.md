---
name: self-verify-and-fix
description: Autonomously run verification checks, diagnose failures, apply minimal targeted fixes, and re-verify before concluding. Use whenever completing code, config, or build tasks.
---

# Self-Verify & Fix Loop

## Workflow
1. Identify the exact verification command(s) for the change (tests, typecheck, lint, build, smoke test).
2. Run verification and read full failure output carefully — never guess from partial snippets.
3. Diagnose root cause and apply the smallest fix at the responsible layer.
4. Re-run the failing check (and related checks if needed).
5. Stop after verification passes or escalate clearly with evidence if blocked after bounded attempts.
