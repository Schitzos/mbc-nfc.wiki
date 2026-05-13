# Security & Silent Shield

## Security Baseline

OWASP MASVS-inspired mobile security adapted for frontend-only assessment:
- NFC card payload privacy
- Offline state integrity
- Safe logging (no sensitive data exposure)
- Safe read/write failure handling

## Silent Shield v1

Production-grade authenticated encryption for NFC card payload.

### Envelope Structure

```
MBC1 (4 bytes) + version (1) + kid (1) + alg (1) + IV (12) + authTag (16) + ciphertext
```

- **Algorithm**: AES-256-GCM via `react-native-quick-crypto`
- **Fresh IV**: Random 12-byte nonce per encryption
- **Integrity**: GCM authentication tag catches any tampering
- **Key ID**: Supports future key rotation

### What's Protected

| Data | Protection |
|------|-----------|
| Member identity | Encrypted, never plain text |
| Balance | Encrypted |
| Visit status & timestamps | Encrypted |
| Transaction logs | Encrypted |
| Write counter | Encrypted |

### Capacity (NTAG215)

- Raw memory: 504 bytes
- NDEF capacity: 480 bytes
- Worst-case payload (5 logs): 362 bytes ✅
- Envelope overhead: 35 bytes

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
- Demo AES key is app-bundled (documented as demo-only)
- Production requires secure provisioning / Android Keystore

## Error Codes

| Code | Meaning |
|------|---------|
| CARD_TAMPERED | Decrypt/integrity failure |
| CARD_UNSUPPORTED | Unknown payload format |
| CARD_CAPACITY_INSUFFICIENT | Payload too large for tag |
| WRITE_FAILED | NFC write threw exception |
| READ_FAILED | NFC read failed |

## Production Hardening (Future)

- Fleet key provisioning and rotation
- Backend audit and reconciliation
- Operator authentication
- Card authenticity verification
- Privacy/retention policy
- App integrity protections
