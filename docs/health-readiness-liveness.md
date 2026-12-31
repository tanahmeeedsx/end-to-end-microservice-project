# Health, Readiness, and Liveness Semantics

## Health endpoints
- **Liveness:** indicates whether the process should be restarted; keep it independent of optional downstream dependencies.
- **Readiness:** indicates whether the instance can safely receive traffic; include dependencies that are essential to serving requests.
- **Startup:** provides extra initialization time before liveness checks begin.

## Design rules
Return fast, bounded responses. Avoid expensive database scans. Do not expose secrets, internal topology, or stack traces in public health responses.

## Validation
Test slow startup, unavailable database, and recovery. Confirm an unhealthy readiness check removes the instance from traffic without creating a restart loop.