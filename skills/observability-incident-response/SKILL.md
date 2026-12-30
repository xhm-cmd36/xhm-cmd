---
name: observability-incident-response
description: Set up structured logging, metrics, tracing, SLO alerts, and blameless incident response playbooks. Use when preparing production services or handling active outages.
---

# Observability & Incident Response

## Observability Pillars
- Logs: structured JSON with correlation/trace ID, level, service, and zero PII/secrets.
- Metrics: RED (Rate, Errors, Duration) and USE (Utilization, Saturation, Errors) with SLO burn-rate alerts.
- Traces: propagate context across HTTP, RPC, queue, and DB boundaries.

## Incident Flow
1. Mitigate impact first (rollback, feature flag, rate limit, failover).
2. Establish timeline, blast radius, and clear comms cadence.
3. After recovery, write a blameless postmortem: Root Cause, Timeline, What Worked, Action Items with owners.
