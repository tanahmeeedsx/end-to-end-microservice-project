# Circuit Breaker Policy

## Purpose
Prevent repeated calls to an unhealthy dependency from exhausting caller resources.

## States
- **Closed:** calls flow normally while failures are measured.
- **Open:** calls fail fast after the configured failure condition.
- **Half-open:** a limited number of probes test recovery.

## Configuration
Choose thresholds and open duration from dependency latency and error characteristics. Pair the breaker with timeouts, bounded concurrency, and carefully scoped retries.

## Validation
Simulate dependency failure and recovery. Confirm the breaker opens, fails fast, probes recovery, and closes without creating retry amplification.