# 4. Security — Silent Shield

## Overview

Silent Shield is the encryption system that protects member data on the NFC card. Without it, anyone with a generic NFC reader app could see member identity, balance, and transaction history.

## What Silent Shield Does

- **Encrypts** all sensitive card data before writing to the NFC tag
- **Authenticates** the data so any tampering is detected on read
- **Prevents** generic NFC apps from seeing member information

## How It Works

### Encryption Method

- **Algorithm:** AES-256-GCM (authenticated encryption)
- **Library:** `react-native-quick-crypto` (native-backed, not JavaScript-only)
- **Mode:** Encrypt-then-authenticate in a single operation (GCM provides both)

### What's Protected

| Data | Protection |
|------|-----------|
| Member identity | Encrypted — not visible to external readers |
| Balance | Encrypted — not visible to external readers |
| Transaction logs | Encrypted — amounts and details hidden |
| Activity session | Encrypted — check-in state hidden |
| Card ID | Encrypted — not exposed in plain form |

### Binary Envelope Format

The NFC card stores a binary envelope (not readable text):

```
┌─────────┬─────────┬─────┬─────┬──────┬──────────┬────────────┐
│ MBC1    │ Version │ KID │ Alg │ IV   │ Auth Tag │ Ciphertext │
│ 4 bytes │ 1 byte  │ 1 B │ 1 B │ 12 B │ 16 bytes │ variable   │
└─────────┴─────────┴─────┴─────┴──────┴──────────┴────────────┘
```

- **MBC1** — magic bytes identifying this as an MBC payload
- **Version** — envelope format version
- **KID** — key identifier (for future key rotation)
- **Alg** — algorithm identifier
- **IV** — initialization vector (unique per write, prevents replay)
- **Auth Tag** — integrity proof (detects any modification)
- **Ciphertext** — the encrypted compact payload

Total overhead: 35 bytes. Worst-case full payload: 362 bytes (fits NTAG215's 504-byte capacity).

## Tamper Detection

Every time the app reads a card, it:

1. Checks for the `MBC1` magic bytes
2. Verifies the envelope version is supported
3. Decrypts using the correct key
4. Validates the GCM authentication tag

If **any** of these fail, the card is rejected as `CARD_TAMPERED`. The app shows:

> "Card data is invalid or modified. Please go to Station."

Tampered cards cannot be reset through the normal flow — they require Station intervention with a fresh registration.

## What Generic NFC Readers See

When someone scans an MBC card with a generic NFC app (like NFC Tools), they see:

- Binary data with no readable fields
- No member name, no balance, no transaction amounts
- Just the `MBC1` header followed by encrypted bytes

## Key Management

### Assessment/Demo Mode (Current)

- An app-bundled demo AES key is used
- Clearly documented as demo-only
- Acceptable for the assessment build

### Production (Future)

- Keys must move to secure provisioning
- Android hardware-backed Keystore for key storage
- Fleet key rotation capability
- No keys committed to the repository

## Security Rules Enforced

| Rule | Implementation |
|------|---------------|
| No plain text sensitive data on card | Silent Shield encrypts all sensitive fields |
| No sensitive data in logs | Redacted in all log output |
| No full member ID on screens | Masked/short reference only |
| Validate before every operation | Decrypt + integrity check on every read |
| Reject malformed payloads | Version, structure, and field validation |
| Clean up NFC sessions | Always close session after success/error/cancel |
| Capacity check before write | Block with `CARD_CAPACITY_INSUFFICIENT` if too large |

## Prototype vs. Production

| Capability | Prototype (Current) | Production (Future) |
|-----------|--------------------|--------------------|
| Encryption | ✅ AES-256-GCM | ✅ AES-256-GCM |
| Tamper detection | ✅ GCM auth tag | ✅ GCM auth tag |
| Key storage | App-bundled demo key | Hardware-backed Keystore |
| Key rotation | Not implemented | Fleet key rotation |
| Operator auth | Not implemented | PIN/biometric |
| Backend reconciliation | Not implemented | Audit sync |
| Card physical authenticity | Not verified | Hardware attestation |

The prototype provides real encryption and real tamper detection. The production gaps are about key management and operational controls, not about the strength of the cryptography itself.
