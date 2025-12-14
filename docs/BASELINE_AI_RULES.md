# Baseline AI Usage Rules

## Scope
- Applies to all use of LLMs/AI assistants in code, docs, tests, and infrastructure.

## Allowed Uses
- Boilerplate generation, doc drafting, test case scaffolding, query examples, code review suggestions.
- Must remain within approved licenses and data handling policies.

## Prohibited or Restricted
- No generation of secrets, credentials, or signing keys.
- No ingestion of proprietary or customer data into external models.
- No unchecked code: every AI-produced artifact must be reviewed and tested.
- Respect licensing: do not paste GPL or incompatible code unless repo is licensed accordingly and explicitly approved.

## Review and Attribution
- Treat AI output as suggestions; humans remain accountable.
- Document when significant AI-generated code is merged (e.g., in PR description); ensure compliance with policy.

## Security and Privacy
- Never share PII, customer data, or internal system details with external AI services.
- Strip tokens/URLs/hostnames before prompts; prefer self-hosted models when handling sensitive info.

## Quality Bar
- Run linters/tests on AI-generated code; verify logical correctness; add or update tests.
- No direct production deploys without human review.
