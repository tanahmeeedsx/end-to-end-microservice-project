# Structured Logging Standard

## Required fields
Use consistent fields for timestamp (UTC), severity, service, environment, version, message, and correlation/trace ID where available.

## Rules
- Emit machine-readable JSON.
- Keep event names stable and messages concise.
- Redact secrets, tokens, payment details, and unnecessary personal data.
- Do not log full request bodies by default.
- Use bounded-cardinality dimensions in metrics, not unique IDs.

## Operations
Define retention, access control, sampling, and log-volume budgets. Validate schema compatibility in tests and dashboards.