# 5. Test Coverage & Quality

## Quality Targets

| Metric | Target |
|--------|--------|
| Unit test coverage | ≥90% of executable source |
| SonarCloud quality gate | Passing (maintainability, reliability, security) |
| npm audit vulnerabilities | 0 known vulnerabilities |
| App stability | No crash in main demo flows |

## Test Levels

| Level | What It Tests | Where It Runs |
|-------|--------------|---------------|
| **Unit** | Tariff calculation, state policies, codec, log rules | Local / CI |
| **Application** | Use cases with test doubles (no real NFC) | Local / CI |
| **Infrastructure** | NFC repository and card codec behavior | Local / device |
| **Presentation** | Screen states, forms, loading/success/error | Local / CI |
| **Device** | Real NFC read/write on physical hardware | Android device |
| **Security** | Silent Shield, tamper handling, redaction | Local / manual |

## What's Tested Automatically

### Domain Layer

- **Parking tariff:** Rp 2,000 per started hour, rounds up correctly
- **Activity state:** Double check-in rejected, double check-out rejected
- **Transaction logs:** FIFO behavior, keeps only latest 5
- **Balance rules:** Insufficient balance blocks checkout without mutation

### Application Layer (Use Cases)

- Station registration writes valid payload
- Station top-up increases balance and logs
- Gate check-in sets status and timestamp
- Terminal check-out calculates fee correctly
- Terminal rejects insufficient balance with guidance
- Scout reads without writing
- Local ledger records correct operations

### Infrastructure Layer

- Card codec encodes/decodes correctly
- Silent Shield encrypts/decrypts successfully
- Tampered payloads are rejected
- Capacity validation blocks oversized payloads

### Presentation Layer

- Role switcher navigation
- NFC availability messaging
- Form validation (top-up amounts)
- Success/error state display

## Test Policy

Every changed source file must have a matching unit test created or updated in the same branch. Exceptions are limited to:

- Generated files
- Static assets
- Documentation-only changes
- Pure type-only files with no runtime behavior

## Quality Gates

### Per Feature Branch (Before Merge)

1. Changed-file unit tests pass
2. Coverage remains ≥90%
3. QA screenshot evidence attached (Android device)
4. No unresolved blocker defects

### Before Final Release

1. Full coverage report shows ≥90%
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
| Top-up | Balance increases, log added |
| Check-in | Status changes, timestamp stored |
| Check-out | Fee calculated, balance deducted, status cleared |
| Double check-in | Rejected with clear message |
| Insufficient balance | Blocked, card stays checked in |
| Generic NFC read | Sensitive data not visible |
| Payload capacity | Oversized payload blocked before write |

## Static Analysis (SonarCloud)

The project integrates with SonarCloud for:

- Code maintainability rating
- Reliability rating
- Security rating
- Coverage visualization
- Code smell and bug detection

The quality gate must pass before submission.

## Security Testing

| Test | Expected Result |
|------|----------------|
| Plain NFC read | No readable member data |
| Debug log review | No sensitive data printed |
| Payload tampering | Card rejected as tampered |
| Unsupported version | Card rejected safely |
| Scout write attempt | No write occurs |
| Ledger privacy | Masked references only |
