---
name: code-review-bug-hunter
description: Review diffs and source files to uncover real bugs, edge cases, race conditions, and security regressions. Use when performing PR reviews or pre-merge audits.
---

# Code Review & Bug Hunter

## Focus Areas (Highest Signal First)
1. Correctness: off-by-one errors, null/undefined handling, silent error swallowing, wrong boundary conditions.
2. Concurrency & state: race conditions, stale closures, non-atomic updates, missing cleanup/cancellation.
3. Security: injection, broken auth/authz, SSRF, path traversal, leaked secrets, unsafe deserialization.
4. Compatibility: breaking API/schema changes, unhandled migration paths, missing feature flags.
5. Tests: missing regression coverage for changed behavior and failure paths.

## Output Format
List findings ordered by severity (`Critical`, `High`, `Medium`, `Low`) with exact file/line, concrete failure scenario, and minimal fix. Skip style nits unless they violate project rules.
