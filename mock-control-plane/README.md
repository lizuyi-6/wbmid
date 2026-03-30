# Mock Control Plane

This service is the only backend the vendor may target.

It provides:

- Socket.IO device gateway on `/ws/device`
- HTTP APIs for OTA dispatch and physical confirmation session creation
- In-memory device state, OTA job state, and confirmation session state
- Test-only endpoints for negative-path confirmation validation

It intentionally excludes tenancy, production persistence, audit sinks, and deployment logic.
