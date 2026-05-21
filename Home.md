# KDX Membership Benefit Card

Offline-first NFC membership card app for a village cooperative. The NFC card is the portable source of truth — no backend required.

## Quick Links

- [[01-Product-Summary]] — What the app does
- [[02-Architecture-Overview]] — Clean Architecture design
- [[03-Requirements-Summary]] — Business and system requirements
- [[04-Security-Silent-Shield]] — Card data protection
- [[05-Test-Coverage-and-Quality]] — Quality gates and coverage
- [[06-Development-Setup]] — How to run locally
- [[07-Release-and-Deployment]] — Release plan and automation

## Status

**Production-ready assessment build** — Full parking MVP validated on ASUS ROG Phone 9 FE + NTAG215.

- 444+ automated tests, 100% line coverage
- AES-256-GCM Silent Shield encryption
- Single-tap NFC operations (readWriteCard atomic model)
- Offline-first, no backend dependency
- Firebase App Distribution via GitHub Actions
- Simulation mode for demo/testing without real wait time
- Balance cap (Rp 5.000.000) prevents overfilling
- Registration safety with wipe & re-register confirmation

## Roles

| Role | Purpose | Key Feature |
|------|---------|-------------|
| Station | Register cards, top-up balance, local ledger | SegmentedControl (Register \| Top Up), balance cap |
| Gate | Check-in members to parking activity | Simulation mode (past timestamp for demo) |
| Terminal | Check-out, calculate fee, deduct balance | Simulation-aware (skips deduction for sim sessions) |
| Scout | Read-only card inspection | Shows "(S)" for simulation check-ins |

## UI Pattern

All screens share: `ImageBackground` (blurred) + `ScreenHeader` + `RadarZone` (animated NFC trigger) + `NfcActionSheet` (scan/success/error/confirm) + `NfcLogPanel` (dev-only)
