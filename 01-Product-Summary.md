# Product Summary

## What Is This?

KDX Membership Benefit Card (MBC) — an offline-first mobile app that uses NFC cards as portable membership cards for a village cooperative. The card stores member identity, balance, activity status, and transaction history directly on the physical tag.

## The Problem

The cooperative needs modern member services even when internet is unstable. Members need a portable card that works without a central database.

## The Solution

One mobile app with four roles:

| Role | What It Does |
|------|-------------|
| **Station** | Register new member cards, top up balance, view local audit ledger |
| **Gate** | Check members into parking (writes entry timestamp to card) |
| **Terminal** | Check members out, calculate duration/fee, deduct balance |
| **Scout** | Read-only inspection of card balance, status, and history |

## Key Facts

- **Tariff**: Rp 2.000 per started hour (parking MVP)
- **Card**: NTAG215 NFC tag
- **Security**: AES-256-GCM encrypted payload (Silent Shield)
- **Offline**: All core flows work without internet
- **Platform**: Android (ASUS ROG Phone 9 FE validated)
- **Coverage**: 100% (444+ tests, 65 suites)

## Flow

```
Register → Top-Up → Check-In (Gate) → Check-Out (Terminal) → Inspect (Scout)
```

## Out of Scope

- Guest flow / guest tariff
- Backend API / central database
- Cloud sync / payment gateway
- iOS NFC write (deferred)
- Gate/barrier hardware integration
