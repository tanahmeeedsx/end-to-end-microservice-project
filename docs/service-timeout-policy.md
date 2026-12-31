# Inter-Service Timeout Policy

## Goals
Bound request duration, prevent resource exhaustion, and make failure behavior predictable across services.

## Policy
- Set explicit connection and response timeouts for every outbound call.
- Keep downstream timeouts below the caller's overall request deadline.
- Use bounded retries only for transient failures and idempotent operations.
- Apply exponential backoff with jitter; do not retry validation or authorization errors.
- Propagate correlation IDs across service boundaries.

## Example budget
For a 3-second API deadline, reserve time for local processing and response serialization; do not allow a downstream call to consume the full budget.

## Validation
Test slow dependencies, connection refusal, and timeout behavior. Confirm that threads/workers are released and errors are observable in logs and metrics.