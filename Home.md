# KDX Membership Benefit Card (MBC)

Welcome to the MBC project wiki. This is a mobile application that turns NFC cards into offline membership cards for a village cooperative.

## Reading Order

Read these pages in sequence for a complete understanding of the project:

| # | Page | What You'll Learn |
|---|------|-------------------|
| 1 | [Product Summary](01-Product-Summary) | What the app does, who it's for, and why it matters |
| 2 | [Architecture Overview](02-Architecture-Overview) | How the app is built and how the pieces fit together |
| 3 | [Requirements Summary](03-Requirements-Summary) | What the app must do (business rules and acceptance criteria) |
| 4 | [Security — Silent Shield](04-Security-Silent-Shield) | How member data is protected on the NFC card |
| 5 | [Test Coverage & Quality](05-Test-Coverage-and-Quality) | How we ensure the app works correctly |
| 6 | [Development Setup](06-Development-Setup) | How to build and run the app locally |
| 7 | [Release & Deployment](07-Release-and-Deployment) | How the app gets from code to a device |

## Quick Facts

- **One app, four roles:** Station, Gate, Terminal, Scout
- **NFC card = source of truth** for member state (no backend needed)
- **Offline-first:** all core flows work without internet
- **Parking is the demo activity** — the flow supports future activities but parking is what's assessed
- **Silent Shield:** AES-256-GCM authenticated encryption protects card data
- **Validated on:** ASUS ROG Phone 9 FE + NTAG215 tags

## Project Status

The application is functional with real NFC. The full parking MVP flow works end-to-end:

Register → Top-Up → Check-In → Check-Out → Scout Inspect
