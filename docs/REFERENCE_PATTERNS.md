# DMS Reference Patterns

## Communication (Sync vs Async)
- Use sync for user-facing reads/writes needing immediate confirmation (metadata CRUD, access checks).
- Use async for downstream side effects (indexing, notification, analytics), long-running flows, and cross-context consistency.
- Prefer command messages for imperative actions; events for state changes; include correlation/causation/tenant IDs and trace context.

## Outbox / Inbox
- Outbox: write domain state and event in one local transaction; background dispatcher publishes to broker with retries and dedup keys.
- Inbox: consumers persist message ID + hash before handling; skip if seen; guarantees idempotent processing; combine with DLQ and retry backoff.

## Saga Patterns
- Orchestration: central workflow service drives steps; best for complex/conditional flows (e.g., ingest -> classify -> index -> notify -> audit) with compensations defined.
- Choreography: services react to events; best for simple flows with minimal coupling; avoid event storms and implicit logic by bounding participants.
- Compensation: define compensating actions per step; ensure idempotent compensations; timeouts and circuit breakers per hop.

## Idempotency and Deduplication
- Idempotency keys per command/event; store processing results keyed by (tenant, key, message ID/version).
- Use deterministic handlers; avoid non-deterministic timestamps without normalization; external calls wrapped with at-least-once semantics.
- Broker-level: Kafka exactly-once via transactions where justified; otherwise at-least-once with app-level dedup; RabbitMQ dedup via inbox and message ID.

## Caching Strategy (Redis)
- Use Redis for: hot metadata, token/session/state, rate limits, feature flags, workflow checkpoints, idempotency records.
- Namespacing: redis logical DBs or key prefixes per tenant + context; enforce TTL per key class; size limits and eviction policies documented.
- Patterns: cache-aside for read-mostly; write-through for critical reference data; write-behind only with reconciliation jobs.
- Consistency: invalidate or update cache on writes; event-driven cache busting; short TTLs for rapidly changing keys.

## Data Consistency Rules
- Within a context: ACID via relational store.
- Across contexts: eventual consistency using events + outbox; reconcile via periodic audits and materialized views.
- Use optimistic locking/version fields on aggregates; enforce schema versioning in payloads; avoid distributed transactions except via Saga.

## Multi-Tenant Considerations (Optional)
- Isolation: per-tenant schemas/DBs or table partitioning; per-tenant queues/partitions when needed; Redis keyspace separation.
- Controls: per-tenant rate limits, quotas, and backpressure; tenant-aware idempotency keys; encrypted tenant-scoped secrets.
- Observability: tenant ID in logs/metrics/traces; dashboards per tenant for noisy-neighbor detection.

## API Gateway and Auth
- Gateway performs OAuth2/OIDC validation (JWT or introspection), rate limits, schema validation, payload size enforcement.
- Propagate auth context (subject, tenant, scopes/roles, auth strength) to services; services re-check authZ via policy engine.
- Use mTLS at mesh for service-to-service; short-lived tokens; refresh rotation; SCIM/SAML bridge optional.
