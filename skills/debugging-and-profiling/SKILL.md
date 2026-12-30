---
name: debugging-and-profiling
description: Diagnose crashes, logic bugs, memory leaks, and performance bottlenecks systematically using evidence and profiling. Use when troubleshooting failing code or slow paths.
---

# Debugging & Profiling

## Workflow
1. Reproduce deterministically with the smallest possible test case or benchmark.
2. Measure before optimizing: collect stack traces, CPU/memory profiles, query plans, or flamegraphs.
3. Form falsifiable hypotheses and isolate one variable per experiment.
4. Fix the root cause cleanly and verify with both the failing case and relevant regression tests.
5. Compare before/after metrics for any performance fix.
