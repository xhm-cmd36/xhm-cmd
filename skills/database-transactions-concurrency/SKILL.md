---
name: database-transactions-concurrency
description: Design safe transactions, isolation levels, locking strategies, and idempotency to prevent race conditions and deadlocks. Use for financial, inventory, or high-contention writes.
---

# Database Transactions & Concurrency

## Workflow
1. Identify invariants (no double-spend, no negative stock, unique constraints, state-machine transitions).
2. Choose the minimal safe isolation level (`READ COMMITTED`, `REPEATABLE READ`, `SERIALIZABLE`) and document anomalies guarded against.
3. Use atomic SQL updates, optimistic locking (version column), or pessimistic locking (`SELECT ... FOR UPDATE`) with consistent lock ordering.
4. Keep transactions short — never hold DB locks across external HTTP/RPC calls.
5. Make retries safe for serialization failures/deadlocks with idempotency keys and exponential backoff.
