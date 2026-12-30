---
name: api-contract-design
description: Design consistent, versioned REST, GraphQL, or event-driven API contracts before implementation. Use when defining endpoints, schemas, error envelopes, pagination, or OpenAPI specs.
---

# API Contract Design

## Workflow
1. Identify consumers, core resources, and auth boundaries (public, user-scoped, service-to-service, admin).
2. Define every operation with method, path, path/query params, request body, response body, and HTTP status codes.
3. Standardize pagination (cursor or offset), filtering, sorting, and idempotency keys for mutating requests.
4. Define a single consistent error envelope (`code`, `message`, `details`, `request_id`).
5. Specify versioning and backwards-compatibility rules before generating server or client code.

## Checklist
- No breaking field renames or removals without versioning or deprecation window.
- Explicit nullability, enums, date/time format (ISO-8601 UTC), and numeric bounds.
- Rate limits, auth scopes, and example payloads documented for each endpoint.
