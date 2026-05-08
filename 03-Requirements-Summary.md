# 3. Requirements Summary

## Business Requirements

| ID | Requirement |
|----|-------------|
| BR-001 | The cooperative must provide modern member services even when internet is unstable |
| BR-002 | MBC acts as a portable member identity and benefit card |
| BR-003 | Member identity, balance, activity status, and recent history live on the NFC card |
| BR-004 | Staff can register member cards and top up balances |
| BR-005 | Members access benefits through tap-based entry and exit |
| BR-006 | Parking is the required MVP activity; extensible for future activities |
| BR-007 | Member benefit tariff: Rp 2,000 per started hour |
| BR-008 | Guest flow is out of scope |
| BR-009 | Sensitive data must not be plainly readable by external NFC apps |
| BR-010 | Submission includes source code, working demo, documentation, and presentation |
| BR-011 | Staff need an offline audit trail and income summary |
| BR-012 | Operators need optional on-screen NFC logs for troubleshooting |

## Core Functional Requirements

### Registration (Station)

- System generates member ID automatically (staff never types it)
- New card starts with zero balance
- If card is already registered: prompt to wipe and re-register or skip
- If card has tampered data: show error, no reset option

### Top-Up (Station)

- Accepts numeric input with preset shortcuts (10k, 20k, 50k, 100k IDR)
- Amount must be positive; no maximum cap
- Reads current balance, adds amount, writes new balance

### Check-In (Gate)

- Reads registered member card
- If not checked in: writes activity ID, entry timestamp, checked-in status
- If already checked in: rejects (double check-in prevention)
- Uses real device time (no simulation mode)

### Check-Out (Terminal)

- Reads checked-in member card
- Calculates duration from entry to exit time
- Applies tariff: Rp 2,000 per started hour (rounds up)
- If balance sufficient: deducts fee, clears visit status, shows breakdown
- If balance insufficient: blocks checkout, keeps checked-in status, directs to Station for top-up

### Inspection (Scout)

- One-tap read-only operation
- Shows balance, visit status, and last 5 transaction logs
- Never modifies card data

### Transaction Logs

- Card stores last 5 transactions (FIFO — oldest removed when adding 6th)
- Each log: nominal, time, activity type

### Local Ledger (SQLite)

- Records REGISTER, TOPUP, and CHECKOUT operations (not check-in)
- Device-local only — not a global cooperative report
- Never overrides card state
- Station can view summary: transaction counts, top-up totals, checkout totals

## Error Handling

The app handles these error conditions with clear user guidance:

| Error | Meaning |
|-------|---------|
| NFC_UNSUPPORTED | Device has no NFC hardware |
| NFC_DISABLED | NFC is turned off |
| SCAN_CANCELLED | Operator cancelled the scan |
| SCAN_TIMEOUT | No card detected in time |
| CARD_UNREGISTERED | Card has no valid MBC payload |
| CARD_TAMPERED | Card data failed integrity check |
| DOUBLE_CHECK_IN | Card is already checked in |
| DOUBLE_CHECK_OUT | Card is not checked in |
| INSUFFICIENT_BALANCE | Balance too low for the fee |
| CARD_CAPACITY_INSUFFICIENT | Payload too large for the card |
| INVALID_DURATION | Exit time not after entry time |
| WRITE_FAILED | NFC write operation failed |

## Non-Functional Requirements

| Area | Requirement |
|------|-------------|
| Offline | All core flows work without internet |
| Integrity | Card state prevents invalid sequential actions |
| Reliability | NFC sessions cleaned up after success, cancel, timeout, or error |
| Usability | Simple enough for cooperative staff |
| Testability | Business rules testable without NFC hardware |
| Coverage | ≥90% automated unit test coverage |
| Quality gate | SonarCloud passing with strong ratings |
| Vulnerabilities | `npm audit` reports 0 known vulnerabilities |
| Platform | Android-first (ASUS ROG Phone 9 FE validated) |
| UI | Signal UI design system |

## Acceptance Criteria (Prototype)

The app is considered complete when:

1. Opens without backend configuration
2. Switches between all four roles
3. Station registers and tops up cards
4. Gate checks in with real device time
5. Terminal checks out with correct fee calculation and display
6. Terminal blocks insufficient balance clearly
7. Scout reads balance, status, and logs
8. Double check-in/out prevented
9. Sensitive data not readable by generic NFC apps
10. Station shows local offline summary
11. ≥90% test coverage
12. SonarCloud quality gate passes
13. 0 npm audit vulnerabilities
14. Works offline for all core flows
