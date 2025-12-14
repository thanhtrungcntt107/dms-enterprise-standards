# Observability Reference

## Principles
- Trace everything that matters: propagate W3C tracecontext and baggage across sync and async hops.
- Correlate logs/metrics/traces via trace/correlation IDs; include tenant ID and request ID.
- Shift-left: instrumentation as part of service templates; runbooks tied to SLOs.

## Logging
- Structured JSON logs with level, timestamp, service, tenant, trace/correlation IDs, auth subject, operation, status, latency.
- PII-scrub at source; redaction for payloads; avoid logging secrets; bounded log size.
- Central aggregation with retention per policy; queryable by tenant and request.

## Metrics
- Service health: RED (Requests, Errors, Duration) for APIs; USE (Utilization, Saturation, Errors) for infrastructure.
- Business KPIs: ingest throughput, queue lag, workflow SLA adherence, cache hit ratio, search latency, storage growth.
- Export standard formats (Prometheus/OpenMetrics); prebuilt dashboards per context and per tenant.

## Tracing
- End-to-end distributed tracing across gateway, mesh, and broker hops; include message IDs for async spans.
- Sampling: head-based at ingress with adaptive tail sampling for errors/latency outliers; configurable per tenant.
- Propagate correlation/causation IDs in events; include schema version and tenant in span attributes.

## Alerting and SLOs
- SLOs aligned to NFRs (availability, latency, error budgets); alerts on burn rate and backlog (queue lag, cache saturation).
- Runbooks for: ingest backlog, indexer lag, cache thrash, auth failure spikes, storage nearing quotas, saga timeout rates.
- On-call hygiene: quiet hours rules, escalation chains, post-incident reviews with action tracking.

## Readiness and Health
- Liveness/readiness endpoints per service; include dependency checks (DB, cache, broker) in readiness.
- Synthetic probes for critical user journeys (upload, search, download, approve workflow).

## Data Pipeline for Telemetry
- Collectors/agents sidecar or daemonset; secured transport; multi-tenant aware labeling.
- Log/metric/trace retention tuned by compliance needs; export to SIEM for security monitoring.
