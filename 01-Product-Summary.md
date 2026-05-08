# 1. Product Summary

## What Is MBC?

The Membership Benefit Card (MBC) is a mobile app for a village cooperative. It replaces paper-based membership tracking with NFC-powered smart cards that work without internet.

Members carry a physical NFC card. The card stores their identity, balance, activity status, and recent transaction history. Staff use the app to manage membership operations by tapping the card.

## The Problem It Solves

Village cooperatives often have unstable internet. Traditional systems that depend on a central server fail when connectivity drops. MBC solves this by putting member state directly on the NFC card — the card itself is the database.

## One App, Four Roles

The app is a single application that switches between four roles depending on who is using it:

| Role | Who Uses It | What It Does |
|------|-------------|--------------|
| **Station** | Cooperative admin | Register new members, top up balance, view local reports |
| **Gate** | Gate operator | Check members in to an activity (tap card on entry) |
| **Terminal** | Terminal operator | Check members out, calculate fee, deduct balance |
| **Scout** | Member (self-service) | Inspect card: view balance, status, and recent history |

## The NFC Card

The NFC card is a portable source of truth. It stores:

- Member identity (encrypted)
- Balance (encrypted)
- Current activity status (checked in or not)
- Last 5 transaction records
- Write counter for traceability
- Silent Shield authentication metadata

All sensitive data is protected by AES-256-GCM encryption. A generic NFC reader app cannot see member identity, balance, or transaction values.

## Parking as the Demo Activity

The assessment requires a parking scenario:

- Member taps card at the Gate to check in
- Member taps card at the Terminal to check out
- Fee is calculated at **Rp 2,000 per started hour** (any fraction rounds up)
- Fee is deducted from card balance

Parking is the first activity. The design supports adding other cooperative activities later, but parking is what gets assessed and demonstrated.

## Offline-First Design

All core operations work without internet:

- Registration — no server call needed
- Top-up — writes directly to card
- Check-in — writes timestamp to card
- Check-out — reads card, calculates fee, deducts, writes back
- Inspection — reads card only

A local SQLite database on the device stores audit records for reporting, but it never overrides what's on the card. The card is always the authority.

## What's Out of Scope

- Guest/non-member flow
- Backend API or cloud sync
- Payment gateway
- Physical gate/barrier hardware
- iOS NFC write (deferred — Android is the validated target)

## Validated Hardware

- **Device:** ASUS ROG Phone 9 FE (Android 14+)
- **NFC Tag:** NTAG215
- **Payload size:** 362 bytes worst-case encrypted (fits within NTAG215's 504-byte capacity)
