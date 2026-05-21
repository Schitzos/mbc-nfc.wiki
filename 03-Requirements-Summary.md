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
| BR-009 | Offline device-side audit trail and income summary |
| BR-010 | Optional on-screen NFC operational logs for troubleshooting |

## Functional Requirements

| ID | Feature | Status |
|----|---------|--------|
| FR-001 | Role switching (Station/Gate/Terminal/Scout) | ✅ Done |
| FR-002 | Station registration (with wipe & re-register safety) | ✅ Done |
| FR-003 | Station top-up (with Rp 5M balance cap) | ✅ Done |
| FR-004 | Gate check-in (real device time) | ✅ Done |
| FR-005 | **Gate simulation mode** (past timestamp for demo/testing) | ✅ Done |
| FR-006 | Terminal check-out with fee calculation | ✅ Done |
| FR-007 | Insufficient balance handling with top-up guidance | ✅ Done |
| FR-008 | Scout card inspection (read-only) | ✅ Done |
| FR-009 | Transaction logs (latest 5, FIFO) | ✅ Done |
| FR-010 | Silent Shield AES-256-GCM | ✅ Done |
| FR-013 | Local SQLite ledger (Station + Terminal real ops only) | ✅ Done |
| FR-014 | Fixed parking MVP tariff (Rp 2.000/started hour) | ✅ Done |
| FR-016 | NTAG215 compact payload with capacity guard | ✅ Done |
| FR-017 | NFC operational log panel (toggleable, dev-only) | ✅ Done |

## Key Business Rules

| Rule | Description |
|------|-------------|
| Balance cap | Top-up rejected if resulting balance > Rp 5.000.000 |
| Registration safety | Already-registered cards show confirm dialog; tampered cards show error only |
| Simulation mode | Gate writes `isSimulation=true` + past timestamp; Terminal skips deduction |
| Simulation ledger | Simulation checkouts do NOT write to SQLite ledger |
| Scout simulation | Shows "(S)" suffix on checked-in status when `isSimulation` |
| Double check-in | Rejected with `ALREADY_CHECKED_IN` error |
| Double check-out | Rejected with `ACTIVE_SESSION_MISSING` error |
| Future sim time | Rejected — simulation time cannot be in the future |

## System Requirements

- One frontend app, four switchable roles
- NFC read/write without backend
- Card payload validation (version, structure, integrity, balance, status)
- Reject unregistered, unsupported, malformed, or tampered cards
- Prevent double check-in and double check-out
- Last 5 transaction logs on card (with `isSimulation` marker)
- Silent Shield authenticated encryption
- Local SQLite ledger for offline reporting (real operations only)
- NFC availability detection and user guidance
- Balance cap enforcement at domain level

## Scope Boundaries

**In scope**: Parking MVP, NFC card operations, offline-first, Signal UI, simulation mode, balance cap, registration safety, documentation, demo

**Out of scope**: Guest flow, backend API, central database, cloud sync, payment gateway, gate hardware, UHF RFID, iOS NFC write

## Acceptance Criteria

- App opens without backend
- All 4 roles functional with RadarZone NFC trigger
- Full parking flow: Register → Top-Up → Check-In → Check-Out → Scout
- Simulation flow: Gate (past time) → Terminal (fee shown, not deducted)
- Balance cap: top-up rejected at Rp 5M limit
- Registration: wipe & re-register confirmation for existing cards
- Sensitive fields not readable by generic NFC apps
- 100% test coverage (444+ tests)
- SonarCloud quality gate passes
- 0 npm audit vulnerabilities
