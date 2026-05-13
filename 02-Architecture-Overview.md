# Architecture Overview

## Clean Architecture

```
Presentation → Application → Domain
Infrastructure → Application/Domain contracts
Domain → no outward dependencies
```

| Layer | Responsibility | Must Not Contain |
|-------|---------------|-----------------|
| Domain | Entities, tariff rules, card state policy, transaction log policy | React components, NFC library calls |
| Application | Use cases: register, top-up, check-in, check-out, inspect | UI rendering, native module details |
| Infrastructure | NFC reader/writer, card codec, Silent Shield, SQLite | Business decisions |
| Presentation | Role switcher, screens, forms, status displays | Direct NFC or crypto calls |

## Tech Stack

| Area | Choice |
|------|--------|
| Framework | React Native CLI + TypeScript |
| NFC | `react-native-nfc-manager` |
| Crypto | `react-native-quick-crypto` (AES-256-GCM) |
| Local DB | SQLite (device-local audit only) |
| UI | Signal UI design system |
| State | Zustand + React Context (DI) |
| Navigation | React Navigation |
| Animations | `react-native-reanimated` |
| Testing | Jest + React Native Testing Library |
| Quality | SonarCloud |

## Domain Model

```typescript
type VisitStatus = 'NOT_CHECKED_IN' | 'CHECKED_IN';
type MbcActivity = 'REGISTER' | 'TOP_UP' | 'CHECK_IN' | 'CHECK_OUT';
type BenefitActivityType = 'PARKING';

type MbcCard = {
  version: number;
  cardId: string;
  member: { memberId: string };
  balance: number;
  currency: 'IDR';
  visitStatus: VisitStatus;
  activeSession?: { activityId: string; activityType: BenefitActivityType; checkedInAt: string };
  transactionLogs: TransactionLog[]; // max 5, FIFO
};
```

## Key Design Decisions

- **NFC card = source of truth** for member state (balance, visit status, activity)
- **SQLite = device-local audit only** — never overrides card state
- **Single-session NFC** — read+transform+write in one tap
- **NTAG215 target** — compact codec fits 362 bytes worst-case within 480-byte NDEF capacity
- **Fixed parking tariff** — Rp 2.000/started hour in one isolated constant
- **Silent Shield envelope** — `MBC1` magic + version + kid + alg + IV + authTag + ciphertext

## Folder Structure

```
src/
  domain/         # Entities, policies, errors
  application/    # Use cases, DTOs
  infrastructure/ # NFC, codec, Silent Shield, SQLite
  presentation/   # Screens, components, stores, theme
  shared/         # Constants, utilities
```
