# Release & Deployment

## Release Automation

- **Channel**: Firebase App Distribution
- **Trigger**: `workflow_dispatch` on `main` → GitHub Actions builds APK → uploads to Firebase
- **Workflow**: `.github/workflows/build.yml`

## Branch Strategy

| Branch | Purpose |
|--------|---------|
| `main` | Protected release branch (triggers distribution) |
| `develop` | Integration branch |
| `feature/*` | Implementation branches |

## Merge Flow

1. Feature work in `feature/*` branch
2. PR into `develop` (requires QA evidence + tests + coverage)
3. Promotion MR from `develop` → `main` (PO merges)
4. `workflow_dispatch` on `main` triggers Firebase App Distribution

## CI/CD Pipeline Stages

```
┌───────────┐     ┌──────┐
│ unit_test │     │ lint │    (parallel)
└─────┬─────┘     └──┬───┘
      └───────┬───────┘
              ▼
    ┌───────────────────────┐
    │  vulnerability_scan   │    npm audit --audit-level=high
    └─────────┬─────────────┘
              ▼
    ┌───────────────────────┐
    │     sonarcloud         │    Coverage + code quality
    └─────────┬─────────────┘
              ▼  (only on workflow_dispatch + main)
    ┌───────────────────────┐
    │      build_apk         │    Bundle JS → Gradle assembleDebug
    └─────────┬─────────────┘
              ▼
    ┌───────────────────────┐
    │    distribute_apk      │    Upload to Firebase "testers" group
    └───────────────────────┘
```

## Quality Gates

Before merge to `develop`:
- Unit tests pass (444+)
- Coverage ≥ 99% (actual: 100%)
- QA screenshot evidence attached
- No unresolved blocker defects

Before release:
- SonarCloud quality gate passes
- `npm audit` reports 0 vulnerabilities
- Full QA use-case evidence package
- Demo captures ready

## Execution Phases (All Complete)

| Phase | Focus | Status |
|-------|-------|--------|
| 0 | Project setup & specs | ✅ |
| 1 | Core domain foundation | ✅ |
| 2 | Station feature | ✅ |
| 3 | Gate feature | ✅ |
| 4 | Terminal feature | ✅ |
| 5 | Scout feature | ✅ |
| 6 | Shared app experience | ✅ |
| 7 | Quality & verification | ✅ |
| 8 | Real NFC integration | ✅ |
| 9 | Design hardening (RadarZone, ScreenHeader) | ✅ |
| 9B | **Simulation mode** | ✅ |
| 9C | **Balance cap, registration safety, vibrant theme** | ✅ |
| 10 | Demo & submission | 🔄 Pending |

## Deliverables

- Source code repository (GitHub)
- Working app (no crashes in demo flows)
- Demo evidence (screenshots/video)
- Technical + non-technical documentation
- 6 explainer documents (`docs/explainer/`)
- Presentation (`docs/PRESENTATION.md`)
- APK via Firebase App Distribution
- GitHub Wiki (this wiki)

## Demo Readiness

- [x] NTAG215 tags prepared
- [x] Android device validated (ASUS ROG 9 FE)
- [x] Station register/top-up tested (incl. balance cap)
- [x] Gate check-in tested (real + simulation)
- [x] Terminal checkout tested (real + simulation)
- [x] Insufficient balance tested
- [x] Scout inspection tested (incl. simulation markers)
- [x] Registration safety tested (wipe & re-register)
- [x] Generic NFC read confirms encrypted payload
- [x] npm audit clean
