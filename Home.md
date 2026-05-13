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
- Single-tap NFC operations
- Offline-first, no backend dependency
- Firebase App Distribution via GitHub Actions

## Roles

| Role | Purpose |
|------|---------|
| Station | Register cards, top-up balance, local ledger |
| Gate | Check-in members to parking activity |
| Terminal | Check-out, calculate fee, deduct balance |
| Scout | Read-only card inspection |
