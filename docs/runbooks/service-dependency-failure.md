# Microservice Dependency Failure Runbook

## Scope
Use when one service reports timeouts or connection failures while calling another service, a database, or Redis. Start with read-only diagnosis and follow the actual deployment topology.

## Triage
1. Identify the caller, dependency, affected endpoint, first observed timestamp, and request/correlation ID.
2. Determine whether the failure is isolated to one instance, one service pair, or the whole platform.
3. Check recent deployments, configuration changes, secret rotations, and infrastructure events.

## Evidence collection
For Docker Compose:
```bash
docker compose ps
docker compose logs --since=15m --tail=200 <caller>
docker compose logs --since=15m --tail=200 <dependency>
docker network inspect <network>
```
For Kubernetes:
```bash
kubectl get pods,svc,endpoints -n <namespace>
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --since=15m
kubectl get events -n <namespace> --sort-by=.lastTimestamp
```
Do not assume the platform uses both runtimes; choose the commands matching the active environment.

## Diagnostic branches
- **DNS:** Resolve the configured service name from the caller's network context.
- **Routing/network policy:** Confirm the caller and dependency share an allowed network path.
- **Listener/port:** Confirm the dependency listens on the configured target port.
- **Readiness:** Distinguish a running process from a ready endpoint.
- **Credentials/TLS:** Check secret version, authentication errors, certificate validity, and trust chain without printing secret values.
- **Capacity:** Review connection pools, worker saturation, CPU/memory pressure, and dependency latency.

## Mitigation
Prefer restoring the dependency or rolling back a confirmed bad configuration over increasing timeouts blindly. Apply changes to one service or workload at a time and preserve logs before restarting.

## Recovery verification
- Dependency health and readiness are stable.
- A representative request succeeds end-to-end.
- Error rate and latency return to baseline.
- Queue depth and retry volume are not growing.
- No duplicate side effects were introduced by retries.

## Follow-up
Document the causal dependency, detection gap, exact change, verification evidence, and an action such as a timeout budget, circuit breaker, bounded retry with jitter, or dependency dashboard. Avoid retries for non-idempotent operations unless idempotency is guaranteed.
