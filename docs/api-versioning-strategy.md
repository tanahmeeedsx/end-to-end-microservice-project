# API Versioning Strategy

## Principles
Prefer backward-compatible additive changes. Treat removals, renames, and semantic changes as breaking changes.

## Contract
Document the supported version, deprecation policy, sunset date, and migration path. Keep request and response schemas versioned and tested. Emit deprecation information before retiring a version.

## Rollout
Deploy consumers that tolerate the new contract before producers depend on it. Track usage by client/version and communicate deadlines.

## Verification
Run contract tests for supported versions and confirm old clients receive the documented behavior during the migration window.