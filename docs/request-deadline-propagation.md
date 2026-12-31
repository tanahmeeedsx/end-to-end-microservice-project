# Request Deadline Propagation

## Principle
A request should have one bounded end-to-end deadline shared across downstream calls.

## Design
- Accept or create a trusted deadline at ingress.
- Propagate remaining time, not a fresh full timeout, to each dependency.
- Reserve time for response handling and cleanup.
- Cancel downstream work when the caller deadline expires where supported.
- Distinguish caller cancellation from dependency failure.

## Validation
Test slow chains of dependencies and verify total request duration remains bounded. Confirm abandoned work does not continue consuming resources.