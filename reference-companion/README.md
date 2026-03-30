# Sanitized Reference Companion

This companion is a safe reference implementation.

Included:

- Device registration
- Heartbeat and telemetry emission
- Signed command verification with a test HMAC secret
- OTA status reporting against the mock control plane
- Physical confirmation acknowledgements with test ECDSA keys
- Optional stdin JSONL bridge for vendor board bring-up

Excluded:

- Production secrets
- Real host install/remove scripts
- Real OTA artifact download logic
- Internal approval, audit, and tenancy behavior
