---
name: cross-file-code-reading
description: Trace behavior across multiple files, modules, and layers of a codebase before changing code. Use when debugging, refactoring, or onboarding to unfamiliar repositories.
---

# Cross-File Code Reading

## Workflow
1. Locate the entrypoint (route, CLI command, event handler, exported function, or test).
2. Follow call graphs, imports, types, and data transformations end-to-end across files.
3. Map config, environment variables, dependency injection, and side effects (DB, cache, queues, HTTP).
4. Record invariants and callers that could break when changing a shared contract.
5. Summarize the trace with clickable file/line references before proposing edits.
