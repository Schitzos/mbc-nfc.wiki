# 2. Architecture Overview

## Design Philosophy

The app uses **Clean Architecture** with clear separation between business logic and technical details. This means:

- Business rules don't depend on React Native or NFC libraries
- The NFC card is treated as a persistence boundary (like a database)
- Each layer has a single responsibility

## Layer Structure

```
Presentation → Application → Domain
Infrastructure → Application/Domain contracts
Domain → no outward dependencies
```

| Layer | What It Does | What It Must NOT Contain |
|-------|-------------|--------------------------|
| **Domain** | Business entities, tariff rules, card state policies | React components, NFC library calls |
| **Application** | Use cases (register, top-up, check-in, check-out, inspect) | UI rendering, native module details |
| **Infrastructure** | NFC reader/writer, card codec, encryption, SQLite | Business decisions |
| **Presentation** | Screens, forms, role switcher, status displays | Direct NFC calls or crypto logic |

## Technology Stack

| Area | Technology |
|------|-----------|
| Mobile framework | React Native CLI |
| Language | TypeScript |
| NFC library | `react-native-nfc-manager` |
| Crypto | `react-native-quick-crypto` (native-backed AES-256-GCM) |
| Local database | SQLite (audit/reporting only) |
| UI system | Signal UI design system |
| Navigation | React Navigation |
| Animations | `react-native-reanimated` |
| State | Zustand / React Context |
| Testing | Jest + React Native Testing Library |
| Static analysis | SonarCloud |

## Key Design Decisions

### NFC Card = Source of Truth

The card stores the authoritative member state. SQLite is only for device-local reporting. If the SQLite data is lost, the card still works. If the card and SQLite disagree, the card wins.

### Single-Session NFC Operations

All card operations (top-up, check-in, check-out) happen in a single NFC tap:
1. Read card
2. Validate state
3. Transform data
4. Write back

This means the member only needs to hold the card once per operation.

### Compact Card Codec

The card payload uses a compact format (`v,c,m,b,i,x,n`) instead of verbose JSON to fit within NTAG215's 504-byte capacity:

- `v` = version
- `c` = card ID
- `m` = member ID
- `b` = balance
- `i` = active session (or null)
- `x` = transaction log tuples (last 5)
- `n` = write counter

Worst-case encrypted size: **362 bytes** (fits NTAG215).

### Silent Shield Envelope

The encrypted payload is stored as a binary envelope on the card:

```
MBC1 (4 bytes) + version (1) + key ID (1) + algorithm (1) + IV (12) + authTag (16) + ciphertext
```

Total overhead: 35 bytes. Generic NFC readers see only binary data — no readable fields.

## Data Flow Example: Check-Out

```
1. Terminal operator taps "Check Out"
2. NfcActionSheet shows "Hold card near device"
3. Member taps card
4. Infrastructure reads NDEF → decrypts Silent Shield → decodes compact payload
5. Application use case validates: is checked in? sufficient balance?
6. Domain calculates: duration × Rp 2,000/started hour
7. Domain deducts fee, clears visit status, appends transaction log
8. Infrastructure encodes → encrypts → writes back to card
9. Infrastructure appends ledger entry to SQLite
10. Presentation shows success with fee breakdown
```

## NfcActionSheet

All NFC operations use a shared bottom sheet component (`NfcActionSheet`) that provides consistent feedback:

- **Scanning** — "Hold card near device"
- **Success** — operation result with details
- **Error** — clear error message with recovery guidance
- **Confirm** — prompts when needed (e.g., re-registration)

## Folder Structure (Simplified)

```
src/
  domain/         → entities, policies, tariff calculator
  application/    → use cases, DTOs
  infrastructure/ → NFC repo, codec, Silent Shield, SQLite
  presentation/   → screens, components, theme, stores
  shared/         → constants, utilities
```
