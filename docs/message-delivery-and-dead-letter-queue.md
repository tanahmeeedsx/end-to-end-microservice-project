# Message Delivery and Dead-Letter Queue Policy

## Delivery semantics
Assume messages may be delivered more than once unless the broker guarantees otherwise. Make consumers idempotent and acknowledge only after durable processing.

## Retry policy
Use bounded retries with backoff for transient errors. Route poison messages to a dead-letter queue with original metadata and failure reason. Avoid infinite immediate retry loops.

## Operations
Monitor queue depth, oldest message age, retry count, and DLQ growth. Define an owner and replay procedure.

## Replay safety
Validate schema compatibility and idempotency before replaying. Replay in controlled batches and preserve an audit trail.