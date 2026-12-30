---
name: unit-test-generator
description: Generate fast, deterministic, high-signal unit tests covering behavior, boundaries, and error paths. Use when adding coverage for new or existing functions and modules.
---

# Unit Test Generator

## Workflow
1. Read the unit under test and existing test files to match framework, helpers, and naming style.
2. Cover the happy path, boundary values, empty/null inputs, error conditions, and key state transitions.
3. Keep tests independent, deterministic (no real clock/network/random flakiness), and focused on observable behavior rather than private internals.
4. Run the new tests to confirm they pass and fail meaningfully if the behavior breaks.
