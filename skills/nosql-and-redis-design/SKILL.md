---
name: nosql-and-redis-design
description: Design NoSQL document/key-value schemas and Redis caching/queue patterns driven by access patterns. Use when modeling MongoDB, DynamoDB, Firestore, or Redis.
---

# NoSQL & Redis Design

## Workflow
1. List all read/write access patterns and latency/throughput targets BEFORE designing collections or keys.
2. Model for query patterns (embedding vs. referencing, partition/sort keys, hot-key avoidance, bounded array sizes).
3. For Redis: use explicit key namespaces (`env:app:entity:id`), mandatory TTLs, cache-aside/invalidation rules, and stampede protection.
4. Plan eviction policy (`allkeys-lru`, `volatile-lru`, etc.), memory budget, and graceful degradation on cache miss/outage.
