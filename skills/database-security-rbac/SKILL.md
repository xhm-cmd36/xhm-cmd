---
name: database-security-rbac
description: Harden database authentication, authorization, least-privilege RBAC, encryption, and auditing. Use when designing schemas, roles, row-level security, or compliance controls.
---

# Database Security & RBAC

## Checklist
1. Separate roles: owner/migration role, app read-write role, read-only analytics role, and break-glass admin.
2. Enforce least privilege per schema/table/column; never run apps as superuser.
3. Apply Row-Level Security (RLS) or strict tenant scoping for multi-tenant tables.
4. Enforce TLS in transit, encryption at rest, parameterized queries only, and secret rotation.
5. Enable audit logging for DDL, privilege changes, and sensitive data reads.
