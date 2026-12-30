---
name: sql-query-optimization
description: Analyze and optimize slow SQL queries using execution plans, indexing strategy, and query rewrites. Use when troubleshooting high DB latency, full table scans, or lock contention.
---

# SQL Query Optimization

## Workflow
1. Inspect `EXPLAIN (ANALYZE, BUFFERS)` (or DB equivalent) to locate real bottlenecks (seq scans, bad row estimates, spills, nested loops).
2. Check indexing: composite index column order (equality → range → sort), covering indexes, partial indexes, avoiding over-indexing writes.
3. Rewrite anti-patterns: `SELECT *`, non-SARGable predicates (`LOWER(col)` / functions on indexed columns), N+1 queries, deep `OFFSET` pagination.
4. Verify identical result sets and benchmark before vs. after on realistic data volume.
