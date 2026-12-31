# Database Connection Pool Sizing

## Principles
A connection pool should match database capacity, application concurrency, and query duration—not simply the number of web workers.

## Sizing inputs
Estimate maximum application replicas, workers per replica, pool size, background jobs, and database connection limits. Reserve capacity for migrations, administration, and other services.

## Controls
Set acquisition timeouts, idle limits, maximum lifetime, and leak detection where supported. Monitor active, idle, waiting, and timed-out connections.

## Validation
Load test representative traffic and confirm the database is not saturated and callers fail predictably when the pool is exhausted.