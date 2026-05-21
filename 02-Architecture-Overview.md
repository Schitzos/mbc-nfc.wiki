# Architecture Overview

## Clean Architecture

```
Presentation → Application → Domain
Infrastructure → Application/Domain contracts
Domain → no outward dependencies
```

| Layer | Responsibility | Must Not Contain |
|-------|---------------|-----------------|
| Domain | Entities, tariff rules, card state policy, transaction log policy, balance limits | React components, NFC library calls |
| Application | Use cases: register, top-up, check-in, check-out, inspect, ledger summary, NFC check | UI rendering, native module details |
| Infrastructure | NFC reader/writer, card codec, Silent Shield, SQLite | Business decisions |
| Presentation | Role screens, fragments, RadarZone, ScreenHeader, NfcActionSheet | Direct NFC or crypto calls |

## Tech Stack

| Area | Choice |
|------|--------|
| Framework | React Native CLI + TypeScript |
| NFC | `react-native-nfc-manager` |
| Crypto | `react-native-quick-crypto` (AES-256-GCM) |
| Local DB | `@op-engineering/op-sqlite` (device-local audit) |
| UI | Signal UI + NativeWind (Tailwind CSS) |
| State | Zustand + React Context (DI) |
| Navigation | React Navigation (native-stack) |
| Animations | `react-native-reanimated` + Animated API |
| Date/Time | `@react-native-community/datetimepicker` + `dayjs` |
| Icons | `react-native-vector-icons` (MaterialIcons) |
| Gradients | `react-native-linear-gradient` |
| Testing | Jest + React Native Testing Library (444+ tests) |
| Quality | SonarCloud + Husky hooks |

## Domain Model

```typescript
type VisitStatus = 'NOT_CHECKED_IN' | 'CHECKED_IN';
type MbcActivity = 'REGISTER' | 'TOP_UP' | 'CHECK_IN' | 'CHECK_OUT';
type BenefitActivityType = 'PARKING';

type ActivitySession = {
  activityId: string;
  activityType: BenefitActivityType;
  checkedInAt: string;
  isSimulation?: boolean;  // NEW: marks simulation check-ins
};

type MbcCard = {
  version: number;
  cardId: string;
  member: { memberId: string };
  balance: number;           // max 5,000,000 (enforced by MAX_CARD_BALANCE)
  currency: 'IDR';
  visitStatus: VisitStatus;
  activeSession?: ActivitySession;
  transactionLogs: TransactionLog[]; // max 5, FIFO
};
```

## Role-Grouped Dependency Injection

Each role gets only the services it needs (Interface Segregation Principle):

```typescript
type StationServices = { registerMemberCardUseCase, topUpMemberCardUseCase, getStationLedgerSummaryUseCase, checkNfcAvailabilityUseCase, cancelNfc };
type GateServices = { checkInActivityUseCase, checkNfcAvailabilityUseCase, cancelNfc };
type TerminalServices = { checkOutActivityUseCase, checkNfcAvailabilityUseCase, cancelNfc };
type ScoutServices = { inspectMemberCardUseCase, checkNfcAvailabilityUseCase, cancelNfc };
```

Accessed via typed hooks: `useStationServices()`, `useGateServices()`, `useTerminalServices()`, `useScoutServices()`

## Key Design Decisions

- **NFC card = source of truth** for member state (balance, visit status, activity)
- **SQLite = device-local audit only** — never overrides card state
- **Single-session NFC** — `readWriteCard(transform)` does read+transform+write in one tap
- **NTAG215 target** — compact codec fits 362 bytes worst-case within 480-byte NDEF capacity
- **Fixed parking tariff** — Rp 2.000/started hour in one isolated constant
- **Balance cap** — `MAX_CARD_BALANCE = 5,000,000` prevents overfilling
- **Simulation on card** — `isSimulation` stored in `activeSession` so Terminal can detect without network
- **Registration safety** — `execute()` (safe) vs `executeWithReset()` (forced overwrite after user confirms)
- **Silent Shield envelope** — `MBC1` magic + version + kid + alg + IV + authTag + ciphertext

## Folder Structure

```
src/
  app/              # App.tsx, navigation, providers, container (DI), services-contract
  domain/           # Entities, policies, errors, factories, config (balance-limits)
  application/      # Use cases (7), DTOs, mappers
  infrastructure/   # NFC repo, codec, Silent Shield, SQLite ledger
  presentation/     # Screens (5), components (14+), stores, context, theme
  shared/           # Constants, utilities
```

## Presentation Layer Components

| Component | Purpose |
|-----------|---------|
| RadarZone | Animated NFC trigger (3 breathing rings + sweep line + pulse + gradient button) |
| ScreenHeader | Title + subtitle + colored badge + back button |
| NfcActionSheet | Bottom sheet: scanning (PulseRing) / success / error / confirm |
| NfcLogPanel | Dev-only toggleable log (variant: dark/light) |
| SignalButton | Primary/secondary action button |
| SignalBottomSheet | Reusable bottom sheet container |
