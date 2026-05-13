# Requirements Summary

## Business Requirements

| ID | Requirement |
|----|-------------|
| BR-001 | Modern member services even with unstable internet |
| BR-002 | MBC acts as portable member identity and benefit card |
| BR-003 | Identity, balance, activity status, and history live on NFC card |
| BR-004 | Staff can register cards and top up balances |
| BR-005 | Members access benefits through tap-based entry/exit |
| BR-006 | MVP activity is member parking (Rp 2.000/started hour) |
| BR-007 | Sensitive data not plainly readable by external NFC apps |
| BR-008 | Non-member guest flow is out of scope |

## Functional Requirements

| ID | Feature | Status |
|----|---------|--------|
| FR-001 | Role switching (Station/Gate/Terminal/Scout) | ✅ Done |
| FR-002 | Station registration | ✅ Done |
| FR-003 | Station top-up | ✅ Done |
| FR-004 | Gate check-in (real device time) | ✅ Done |
| FR-006 | Terminal check-out with fee calculation | ✅ Done |
| FR-007 | Insufficient balance handling | ✅ Done |
| FR-008 | Scout card inspection | ✅ Done |
| FR-009 | Transaction logs (latest 5, FIFO) | ✅ Done |
| FR-010 | Silent Shield AES-256-GCM | ✅ Done |
| FR-013 | Local SQLite ledger | ✅ Done |
| FR-014 | Fixed parking MVP tariff | ✅ Done |
| FR-016 | NTAG215 compact payload | ✅ Done |
| FR-017 | NFC operational log panel | ✅ Done |

## System Requirements

- One frontend app, four switchable roles
- NFC read/write without backend
- Card payload validation (version, structure, integrity, balance, status)
- Reject unregistered, unsupported, malformed, or tampered cards
- Prevent double check-in and double check-out
- Last 5 transaction logs on card
- Silent Shield authenticated encryption
- Local SQLite ledger for offline reporting
- NFC availability detection and user guidance

## Scope Boundaries

**In scope**: Parking MVP, NFC card operations, offline-first, Signal UI, documentation, demo

**Out of scope**: Guest flow, backend API, central database, cloud sync, payment gateway, gate hardware, UHF RFID, iOS NFC write

## Acceptance Criteria

- App opens without backend
- All 4 roles functional
- Full parking flow: Register → Top-Up → Check-In → Check-Out → Scout
- Sensitive fields not readable by generic NFC apps
- 100% test coverage (444+ tests)
- SonarCloud quality gate passes
- 0 npm audit vulnerabilities
