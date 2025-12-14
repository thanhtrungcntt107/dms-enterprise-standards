# DMS Reference Architecture

## Bounded Contexts (DDD)
- Ingestion: intake, checksum, AV scan, dedup, metadata bootstrap.
- Classification: taxonomy, labels, sensitivity, retention class.
- Metadata: document metadata, relationships, facets; owns relational schema.
- Content Storage: blob orchestration (S3-compatible), encryption, retention/legal hold.
- Search: indexing, relevance, redaction flags; async index updates.
- Workflow: approvals, SLA timers, escalations; Saga orchestrations.
- Notification: email/SMS/push/webhook dispatch.
- Access Control: authZ, policies (RBAC + ABAC), sharing, link policies.
- Audit/Compliance: immutable audit log, evidence packs, policy decisions.
- Tenant/Billing: tenant lifecycle, quotas, limits, metering.
- Integration/Webhooks: outbound webhooks, connectors (e-sign, archive), API subscriptions.
- Admin/Config: feature flags, configuration, schema/catalog governance.

## Topology and Components
- API Gateway: north-south entry; OAuth2/OIDC; rate limits; request signing; WAF.
- Service Mesh: east-west mTLS, traffic policy, retries, circuit breaking.
- Microservices per context; stateless by default; sidecars for mesh/telemetry.
- Message Broker: RabbitMQ (command/worker, routing) or Kafka (high-throughput events, retention).
- Datastores: pluggable MySQL/PostgreSQL/MSSQL for metadata; object storage for content; Redis for cache and coordination.
- Observability Stack: logs/metrics/traces collectors; dashboards; alerting.

## Communication Rules
- Sync (request/response): API Gateway to edge-facing services; low-latency reads; idempotent POST/PUT where possible.
- Async (events/commands): cross-context side effects, indexing, notifications, workflow progression; prefer async for non-critical path.
- Event envelope: correlation/causation IDs, tenant ID, schema version, trace context, PII flags, TTL/expiry, idempotency key.
- Backpressure: consumer autoscale; DLQs; rate limits; priority queues per tenant/context when needed.

## Data Consistency
- Default: eventual consistency across contexts; strong consistency inside a bounded context.
- Patterns: transactional outbox for event publish; inbox for idempotent consumption; sagas for cross-context workflows; compensate on failure.
- Schema governance: expand/contract migrations; contract tests per datastore flavor.

## Multi-Tenancy (Optional)
- Modes: pooled (shared control plane, logical isolation) or siloed (per-tenant data plane).
- Isolation: tenant ID propagated in APIs/events; per-tenant schemas/namespaces; Redis keyspaces; quotas and rate limits per tenant; dedicated queues/partitions for noisy-neighbor protection.

## API Gateway and Auth Flows
- OAuth2/OIDC Authorization Code + PKCE; token introspection or JWT validation at gateway.
- Gateway enforces authN/Z, rate limits, schema validation, request-size limits; injects trace context and correlation IDs.
- Mesh enforces mTLS and policy; service-level authZ checks with policy-as-code.

## Scalability and Resilience
- Horizontal scaling for stateless services; partitioning/sharding for metadata; topic/queue partition scaling.
- Resilience: retries with jitter, circuit breakers, bulkheads, fallback read-only modes.
- Disaster readiness: multi-AZ default; multi-region optional per data residency; RPO/RTO defined in NFRs.
