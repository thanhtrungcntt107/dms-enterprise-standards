# Security Reference

## Identity and Access
- OAuth2/OIDC Authorization Code + PKCE for user flows; client credentials for service-to-service; optional SAML bridge.
- Central policy engine (RBAC + ABAC) with default deny; SoD for admin roles; approval workflows for privilege escalation.
- Token practices: short-lived access tokens; rotating refresh tokens; audience-bound; proof-of-possession or DPoP where supported.

## Zero Trust and Network
- mTLS between services (mesh enforced); cert rotation automated; least-privilege network policies.
- API Gateway + WAF for edge; rate limiting, anomaly detection; request/response size limits; schema validation.
- Service mesh for retries/circuit breaking with budgets; per-tenant and per-route QoS when needed.

## Data Protection
- TLS 1.2+ in transit; AES-256 at rest; envelope encryption for blobs; key rotation <= 90 days; KMS/HSM-backed keys.
- Field-level encryption for sensitive attributes; PII tagging; data minimization; redaction in logs and exports.
- Secrets: centralized vault; no secrets in code/images; auto-rotation; dual control for key operations; audit all access.

## Application Security
- Secure coding: input validation, output encoding, CSRF protections for web clients, anti-automation (rate limits, captcha where needed).
- Supply chain: signed images, SBOMs, SCA/SAST/DAST gates; provenance verification.
- Endpoint controls: signed URLs for content access; time-bound and scope-bound links; download/upload size and rate limits.

## Multi-Tenancy
- Tenant ID propagated in tokens, headers, and events; isolation via schemas/DBs, caches, queues; per-tenant encryption contexts where feasible.
- Policy segregation: tenant-specific authZ rules and rate limits; noisy-neighbor protection via quotas and priority queues.

## Audit and Compliance
- Immutable audit log for authN/Z decisions, admin actions, data access, crypto operations; time-synced events; tamper-evident storage.
- Evidence packs for compliance; access reviews; retention/legal hold enforcement; right-to-erasure where legally allowed.

## Incident Response
- Playbooks for auth failures, key compromise, queue poisoning, cache breach, data exfiltration; automatic revocation and token blacklist.
- Detection: SIEM integration; alerts on anomaly patterns (login velocity, tenant spikes, queue DLQ growth).
