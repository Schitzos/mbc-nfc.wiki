# Test Coverage & Quality

## Quality Metrics

| Metric | Value | Target |
|--------|-------|--------|
| Automated tests | **444+** | — |
| Test suites | **65** | — |
| Statement coverage | **100%** | ≥99% |
| Line coverage | **100%** | ≥99% |
| Branch coverage | **99%+** | ≥99% |
| Function coverage | **96%+** | ≥96% |
| npm audit vulnerabilities | **0** | 0 |
| SonarCloud quality gate | **PASSED** | Pass |

## Test Levels

| Level | What It Tests | Where It Runs |
|-------|--------------|---------------|
| **Unit** | Tariff calculation, state policies, codec, log rules, balance limits | Local / CI |
| **Application** | Use cases with test doubles (incl. simulation paths) | Local / CI |
| **Infrastructure** | NFC repository, card codec, Silent Shield | Local / device |
| **Presentation** | Screens, hooks, stores, components, fragments | Local / CI |
| **Device** | Real NFC read/write on physical hardware | Android device |
| **Security** | Silent Shield, tamper handling, redaction | Local / manual |

## Key Test Files (Phase 9B/9C additions)

| Test File | What It Covers |
|-----------|---------------|
| `check-in-simulation.use-case.test.ts` | Simulation check-in, future-time rejection |
| `check-out-simulation.use-case.test.ts` | Simulation checkout skips balance deduction |
| `top-up-balance-cap.use-case.test.ts` | MAX_CARD_BALANCE enforcement |
| `register-member-card-reset.use-case.test.ts` | Wipe & re-register flow |
| `useGateActions-simulation.test.ts` | Gate hook simulation state management |

## What's Tested Automatically

### Domain Layer
- Parking tariff: Rp 2,000 per started hour, rounds up correctly
- Activity state: Double check-in rejected, double check-out rejected
- Transaction logs: FIFO behavior, keeps only latest 5, simulation markers
- Balance rules: Insufficient balance blocks checkout; balance cap blocks top-up

### Application Layer (Use Cases)
- Station registration writes valid payload
- Station registration detects already-registered cards
- Station `executeWithReset()` overwrites with fresh IDs
- Station top-up increases balance and logs
- Station top-up rejects amounts exceeding Rp 5.000.000
- Gate check-in sets status, timestamp, and `isSimulation` flag
- Gate check-in rejects future simulation timestamps
- Terminal check-out calculates fee correctly
- Terminal skips balance deduction for simulation sessions
- Terminal skips ledger write for simulation sessions
- Terminal rejects insufficient balance with guidance
- Scout reads without writing

### Infrastructure Layer
- Card codec encodes/decodes correctly (including `isSimulation` field)
- Silent Shield encrypts/decrypts successfully
- Tampered payloads are rejected
- Capacity validation blocks oversized payloads

### Presentation Layer
- Role switcher navigation
- NFC availability messaging
- Form validation (top-up amounts)
- Success/error/confirm state display
- Simulation toggle and date picker interaction
- RadarZone rendering and accessibility

## Test Policy

Every changed source file must have a matching unit test created or updated in the same branch. Exceptions limited to: generated files, static assets, documentation-only changes, pure type-only files.

## Quality Gates

### Per Feature Branch (Before Merge)
1. Changed-file unit tests pass
2. Coverage remains ≥90% (actual: 100%)
3. QA screenshot evidence attached (Android device)
4. No unresolved blocker defects

### Before Final Release
1. Full coverage report shows 100%
2. SonarCloud quality gate passes
3. `npm audit` reports 0 vulnerabilities
4. QA use-case evidence package complete
5. Demo captures ready

## Device Testing

### Validated Configuration
- **Device:** ASUS ROG Phone 9 FE (Android 14+)
- **NFC Tag:** NTAG215
- **Platform:** Android (iOS excluded from assessment scope)

### Device Test Scenarios

| Scenario | What's Verified |
|----------|----------------|
| Register card | Payload written, Scout can read it |
| Register already-registered card | Confirm dialog shown, wipe works |
| Top-up | Balance increases, log added |
| Top-up exceeding cap | Rejected with BALANCE_CAP_EXCEEDED |
| Check-in (real time) | Status changes, timestamp stored |
| Check-in (simulation) | isSimulation flag stored on card |
| Check-out (real) | Fee calculated, balance deducted |
| Check-out (simulation) | Fee shown, balance NOT deducted |
| Double check-in | Rejected with clear message |
| Insufficient balance | Blocked, card stays checked in |
| Generic NFC read | Sensitive data not visible |
| Payload capacity | Oversized payload blocked before write |
