# Security & Silent Shield

## Security Baseline

OWASP MASVS-inspired mobile security adapted for frontend-only assessment:
- NFC card payload privacy (AES-256-GCM)
- Offline state integrity (GCM auth tag)
- Safe logging (no sensitive data exposure)
- Safe read/write failure handling
- Balance cap enforcement (domain-level guard)
- Registration safety (confirm before overwrite)

## Silent Shield v1

Production-grade authenticated encryption for NFC card payload.

### Envelope Structure

```
MBC1 (4 bytes) + version (1) + kid (1) + alg (1) + IV (12) + authTag (16) + ciphertext
Total overhead: 35 bytes
```

- **Algorithm**: AES-256-GCM via `react-native-quick-crypto`
- **Fresh IV**: Random 12-byte nonce per encryption (every write)
- **Integrity**: GCM authentication tag catches any tampering
- **Key ID**: Supports future key rotation

### What's Protected

| Data | Protection |
|------|-----------|
| Member identity | Encrypted, never plain text |
| Balance | Encrypted (max Rp 5.000.000) |
| Visit status & timestamps | Encrypted |
| Active session (incl. isSimulation flag) | Encrypted |
| Transaction logs (incl. simulation markers) | Encrypted |
| Write counter | Encrypted |

### Capacity (NTAG215)

- Raw memory: 504 bytes
- NDEF capacity: 480 bytes
- Worst-case payload (5 logs): 362 bytes ✅
- Envelope overhead: 35 bytes
- Safety margin: 118 bytes (25%)

### Validation on Read

1. Verify `MBC1` magic marker
2. Check envelope version
3. Decrypt with AES-256-GCM (key from `kid`)
4. If decrypt fails → `CARD_TAMPERED`
5. Validate schema, balance ≥ 0, status, timestamps, log count ≤ 5

### Security Rules

- Generic NFC apps cannot read sensitive fields
- No plain JSON, Base64-only, or XOR obfuscation
- Debug logs never expose decoded payloads or keys
- Local ledger uses masked member references only
- NfcLogPanel (dev-only) records safe operational events only
- Demo AES key is app-bundled (documented as demo-only)
- Production requires secure provisioning / Android Keystore
- Simulation mode guarded by `__DEV__` — not in production builds

## Additional Security Layers

| Layer | Protection |
|-------|-----------|
| Registration safety | `execute()` checks existing data; `executeWithReset()` only after user confirms |
| Balance cap | `MAX_CARD_BALANCE = 5,000,000` — domain-level guard in top-up transform |
| Member ID masking | System-generated ID, shown as `MBC-***` in UI, never exposed in full |
| Ledger privacy | Only masked references stored; simulation ops skip ledger entirely |
| NFC session cleanup | `cancel()` properly closes NFC sessions on dismiss |

## Error Codes

| Code | Meaning |
|------|---------|
| CARD_TAMPERED | Decrypt/integrity failure |
| CARD_ALREADY_REGISTERED | Card has valid MBC data (triggers confirm dialog) |
| CARD_HAS_EXISTING_DATA | Card has non-MBC data (triggers confirm dialog) |
| CARD_CAPACITY_INSUFFICIENT | Payload too large for tag |
| BALANCE_CAP_EXCEEDED | Top-up would exceed Rp 5.000.000 |
| INSUFFICIENT_BALANCE | Not enough balance for checkout fee |
| ALREADY_CHECKED_IN | Double check-in attempt |
| WRITE_FAILED | NFC write threw exception |
| READ_FAILED | NFC read failed |
| UNREGISTERED_CARD | No MBC data on card |

## Production Hardening (Future)

- Fleet key provisioning and rotation
- Backend audit and reconciliation
- Operator authentication (PIN/biometric)
- Card authenticity verification
- Privacy/retention policy
- App integrity protections
- Remove or admin-gate simulation mode
