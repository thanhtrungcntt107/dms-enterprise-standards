# Baseline Engineering Standards

## Repository Structure
- `src/` application code by domain/bounded context; avoid deep nesting; keep interfaces/contracts near use.
- `tests/` mirrors src structure; include contract and integration tests; fixtures in `tests/fixtures`.
- `docs/` ADRs, runbooks, threat models, API/event contracts, architecture diagrams.
- `infra/` IaC (Terraform/Helm/Kustomize); environment overlays under `infra/envs/<env>`.
- `scripts/` developer tooling; `Makefile` or `justfile` optional; keep commands reproducible.
- `configs/` app configuration templates (non-secret); schema-validated.
- `ci/` pipeline definitions if repo-specific; otherwise follow org templates.
- `tools/` codegen, linters, hooks.

## Coding Standards and Style
- Language-specific linters/formatters enforced (e.g., Go fmt/vet, eslint+prettier, black+ruff, ktlint).
- 12-factor: externalize config; no secrets in code; immutable artifacts.
- Error handling: return typed errors; include correlation/trace IDs in logs; use ProblemDetails for HTTP.
- Logging: structured JSON; levels consistent; no PII unless masked/tokenized.
- Testing: unit + integration; contract tests for external dependencies; deterministic tests; seed randomness.
- Dependencies: pin versions; no direct dependency on unapproved licenses; avoid vendoring secrets.

## API Standards (REST)
- Versioning: `/v1` prefix; backward-compatible changes preferred; breaking changes require new version.
- Resource naming: nouns, plural; standard verbs: GET, POST (create/action), PUT/PATCH (update), DELETE.
- Pagination: cursor-based preferred; include `nextCursor`, `prevCursor`, `limit`.
- Errors: RFC 7807 ProblemDetails body with `type`, `title`, `status`, `detail`, `instance`, `correlationId`.
- Idempotency: support idempotency keys for unsafe operations; retry-safe.
- Filtering/sorting: whitelist fields; validate; avoid SQL injection via parameterization.
- Auth: OAuth2/OIDC; bearer tokens; scope/role checks; mTLS for service-to-service when applicable.

## Event Standards
- Naming: `<Domain>.<Entity>.<Action>` (PascalCase domain/entity, verb past tense e.g., `Ingestion.Document.Stored`).
- Envelope: `eventId`, `eventType`, `schemaVersion`, `occurredAt`, `tenantId`, `correlationId`, `causationId`, `traceContext`, `idempotencyKey`, `ttl`, `piiFlag`.
- Payloads are schema-versioned; use semantic versions; only additive changes within minor versions.
- Contracts: AsyncAPI or JSON Schema; stored in `docs/events/` or contract repo; breaking changes require new schemaVersion.
- Delivery semantics: at-least-once default; consumers idempotent; DLQ and retry with backoff.

## Security Policies
- AuthN/Z: OAuth2/OIDC; default deny; policy-as-code (RBAC+ABAC); SoD for admin.
- Token handling: short-lived access tokens; rotated refresh tokens; audience-bound; store server-side only in secure caches; never log tokens.
- PII: classify fields; mask/redact in logs; encrypt sensitive fields (field-level where needed); avoid exporting PII to events unless tagged.
- Secrets: managed via vault; no secrets in repo/images; rotation policy; access audited; use workload identity where possible.
- Transport/at-rest: TLS 1.2+; AES-256 at rest; mTLS for service mesh.

## Data Policies
- Migrations: expand/contract pattern; backwards compatible writes/reads; blue/green or online migrations; versioned migration scripts under `infra/migrations`.
- Compatibility: avoid breaking API/event contracts; dual-write/dual-read during transitions; feature flags for cutover.
- Retention/GDPR-like: implement retention schedules; deletion/erasure workflows; legal hold overrides; audit evidence for retention actions.
- Backups: PITR for relational; versioning for object storage; integrity checks; documented restore drills.

## CI Gates
- Lint/format enforced; fail build on violations.
- Tests: unit + integration; minimum coverage thresholds defined per repo; flaky tests quarantined quickly.
- Security scans: SAST, dependency/VEX scans, secrets scanning; container image scan; SBOM generation.
- Policy checks: license allowlist; IaC security (tfsec/kube-score/kics) if infra present.

## Definition of Done (DoD)
- Code reviewed; tests passing; linters clean; coverage meets target.
- Docs updated (API, events, runbooks if ops-impacting); ADR created when architecture decisions change scope.
- Observability: metrics/logs/traces added for new paths; alerts/runbooks updated.
- Security: threat model updated if new attack surface; secrets handled per policy.
- Deployment: feature flagged if risky; rollout plan documented; migration steps automated and tested.
