# 7. Release & Deployment

## Release Strategy

The app follows a milestone-based release approach. Each milestone must pass its exit criteria before advancing.

## Delivery Channel

**Firebase App Distribution** is the official Android delivery channel.

- Merge to `main` triggers GitHub Actions
- GitHub Actions builds the Android APK
- APK is uploaded to Firebase App Distribution
- Testers/reviewers install from Firebase

## Release Flow

```
feature/* → develop → main → GitHub Actions → Firebase App Distribution
```

1. **Feature branches** — individual work
2. **develop** — integration and QA validation
3. **main** — release-ready code only
4. **GitHub Actions** — automated build and distribution on merge to `main`

## Milestones

| Milestone | Scope | Status |
|-----------|-------|--------|
| M0 — Repository Baseline | Git setup, branch strategy, README | ✅ Complete |
| M1 — Architecture Skeleton | React Native project, Clean Architecture folders, test baseline | ✅ Complete |
| M2 — Offline Card Rules | Tariff, state policies, transaction logs, SQLite ledger | ✅ Complete |
| M3 — Role Use Cases | Station, Gate, Terminal, Scout use cases | ✅ Complete |
| M4 — NFC & Silent Shield | Real NFC read/write, encryption, card codec | ✅ Complete |
| M5 — UI & Demo Hardening | Signal UI, demo captures, SonarCloud, release automation | In Progress |

## Quality Gates Before Release

### Per Feature PR

- [ ] Automated tests pass
- [ ] Coverage remains ≥90%
- [ ] QA screenshot evidence on Android device
- [ ] No blocker defects

### Before Final Submission

- [ ] Full coverage ≥90%
- [ ] SonarCloud quality gate passes
- [ ] `npm audit` = 0 vulnerabilities
- [ ] QA use-case evidence package complete
- [ ] Demo captures ready
- [ ] Firebase App Distribution working

## Submission Package

The final delivery includes:

| Item | Format |
|------|--------|
| Source code | GitHub repository link |
| Working app | APK via Firebase App Distribution |
| Demo evidence | Screenshots and/or short video |
| Technical documentation | Wiki + spec files in repository |
| Non-technical documentation | Product summary and stakeholder guide |
| Presentation | Covers UI/UX, software design, construction, quality, deployment, security |

## Demo Readiness Checklist

- [ ] NTAG215 tags prepared
- [ ] Android device ready (ASUS ROG Phone 9 FE)
- [ ] App installed on device
- [ ] Station: register tested
- [ ] Station: top-up tested
- [ ] Gate: check-in tested
- [ ] Terminal: check-out tested
- [ ] Terminal: insufficient balance tested
- [ ] Scout: inspection tested
- [ ] Generic NFC read confirms data is encrypted
- [ ] Demo capture (images/video) saved
- [ ] Known limitations documented

## Known Prototype Limitations

These are honest gaps between the assessment prototype and a production system:

| Area | Prototype | Production Would Need |
|------|-----------|----------------------|
| Key management | App-bundled demo key | Hardware-backed Keystore, fleet rotation |
| Operator auth | None | PIN/biometric for Station access |
| Multi-device sync | Each device has its own ledger | Backend reconciliation |
| Card recovery | Re-register only | Lost card recovery flow |
| iOS support | Not validated | Full iOS NFC write testing |
| Physical card auth | Not verified | Hardware attestation |

These gaps are documented honestly. The prototype demonstrates real encryption, real NFC operations, and real business logic — the production gaps are about operational controls, not about whether the core system works.
