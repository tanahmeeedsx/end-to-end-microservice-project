# Correlation ID Propagation

## Contract
Accept a validated request ID from trusted ingress or generate one when absent. Propagate it through HTTP clients, message headers, and asynchronous jobs.

## Logging
Include the correlation ID, service name, route, and trace context in structured logs. Do not use request IDs as metric labels because they create high cardinality.

## Security
Treat externally supplied IDs as untrusted strings: enforce length and character limits and never place secrets or personal data in them.

## Verification
Send a request through multiple services and confirm logs can be joined by the same ID. Test missing, malformed, and duplicate IDs.