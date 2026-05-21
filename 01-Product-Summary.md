# Product Summary

## What Is This?

KDX Membership Benefit Card (MBC) — an offline-first mobile app that uses NFC cards as portable membership cards for a village cooperative. The card stores member identity, balance, activity status, and transaction history directly on the physical tag.

## The Problem

The cooperative needs modern member services even when internet is unstable. Members need a portable card that works without a central database.

## The Solution

One mobile app with four roles:

| Role | What It Does |
|------|-------------|
| **Station** | Register new member cards, top up balance (with Rp 5M cap), view local audit ledger. Uses SegmentedControl to switch between Register and Top Up modes. |
| **Gate** | Check members into parking. Supports **Simulation Mode** — operator can set a past entry time for testing/demo without waiting real parking duration. |
| **Terminal** | Check members out, calculate duration/fee (Rp 2.000/started hour), deduct balance. Detects simulation sessions and skips deduction, showing fee as "(not deducted)". |
| **Scout** | Read-only inspection of card balance, status, and history. Shows "(S)" suffix for simulation check-ins. |

## Key Facts

- **Tariff**: Rp 2.000 per started hour (parking MVP)
- **Balance Cap**: Rp 5.000.000 maximum card balance
- **Card**: NTAG215 NFC tag (480 bytes NDEF capacity)
- **Payload**: 362 bytes worst-case encrypted (fits comfortably)
- **Security**: AES-256-GCM encrypted payload (Silent Shield)
- **Offline**: All core flows work without internet
- **Platform**: Android (ASUS ROG Phone 9 FE validated)
- **Coverage**: 100% (444+ tests, 65 suites)
- **Simulation**: Dev-only mode at Gate for demo/testing

## Flow

```
Register → Top-Up → Check-In (Gate) → Check-Out (Terminal) → Inspect (Scout)
```

### Simulation Flow

```
Gate (Simulation ON, past time) → Check-Out (Terminal) → Fee shown but NOT deducted
```

## Key Business Changes (Phase 9B/9C)

| Feature | Description |
|---------|-------------|
| Simulation Mode | Gate can set past entry time; Terminal skips deduction for simulated sessions |
| Balance Cap | Top-up rejects amounts that would exceed Rp 5.000.000 |
| Registration Safety | Already-registered cards show confirm dialog (Wipe & Re-register / Skip) |
| RadarZone | Shared animated NFC trigger component on all 4 role screens |
| ScreenHeader | Consistent header with title, subtitle, colored badge, back navigation |

## Out of Scope

- Guest flow / guest tariff
- Backend API / central database
- Cloud sync / payment gateway
- iOS NFC write (deferred)
- Gate/barrier hardware integration
