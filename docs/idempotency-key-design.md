# Idempotency Key Design

## Purpose
Prevent duplicate side effects when clients retry requests after timeouts or network failures.

## Contract
- Require a client-generated key for operations that must not be repeated.
- Scope keys by authenticated principal and operation.
- Persist the key, request fingerprint, processing state, and response outcome.
- Reject reuse of a key with a different request payload.
- Define retention and expiry based on business retry windows.

## Concurrency
Enforce uniqueness atomically in the database; an application-only check is race-prone. Handle in-progress requests explicitly.

## Tests
Cover duplicate submissions, concurrent requests, changed payloads, process crashes, and expiry. Verify that one logical operation produces one side effect.