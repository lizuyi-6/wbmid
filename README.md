# networksafe-nev-vendor

Restricted vendor repository template for a new NEV hardware program.

## Purpose

This repository is the only codebase an external hardware vendor should receive.
It intentionally excludes:

- Control-plane authentication and tenancy code
- Production audit logging and rate limiting internals
- Real API keys, device keys, and customer data
- AI agents, scanners, and unrelated dashboard modules
- Production migration history and full database internals

## What The Vendor Owns

- Hardware design files for the new NEV device
- Firmware and local board logic
- Linux companion or equivalent local bridge
- Integration against the mock control plane in this repository
- Acceptance evidence under `deliverables/`

## What Stays Internal

- The real `DeviceGateway`
- The real OTA artifact store
- Real physical confirmation verification and approval flow
- Authentication, auditing, tenancy, deployment, and release operations

## Quick Start

```bash
npm install
npm run dev:mock-control-plane
npm run dev:companion
npm run test:acceptance
```

## Layout

- `contracts/`: stable interfaces the vendor may depend on
- `mock-control-plane/`: in-memory Socket.IO + HTTP mock for development
- `reference-companion/`: sanitized companion reference implementation
- `acceptance-tests/`: black-box acceptance flow against the mock control plane
- `deliverables/`: placeholder for external handoff artifacts

## Handoff Rules

- Do not add production secrets to this repository.
- Do not depend on internal repo paths or symbols.
- Request interface changes through a documented change request, not by editing hidden internal systems.


## Export Metadata

See [EXPORT_MANIFEST.md](./EXPORT_MANIFEST.md) before sharing this repository.
