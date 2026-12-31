# Graceful Shutdown and Request Draining

## Goals
Stop accepting new work, finish in-flight requests within a bounded window, and release resources cleanly.

## Sequence
1. Receive termination signal.
2. Mark instance unready so traffic stops routing to it.
3. Stop accepting new requests or messages.
4. Allow in-flight work to finish until the shutdown deadline.
5. Close database, broker, and telemetry connections.
6. Exit with a clear status.

## Validation
Test termination during active HTTP requests and message processing. Align application timeout with orchestrator termination grace period and load-balancer deregistration delay.