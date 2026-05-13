# Release & Deployment

## Release Automation

- **Channel**: Firebase App Distribution
- **Trigger**: Merge to `main` → GitHub Actions builds debug APK → uploads to Firebase
- **Workflow**: `.github/workflows/build.yml`

## Branch Strategy

| Branch | Purpose |
|--------|---------|
| `main` | Protected release branch (triggers distribution) |
| `develop` | Integration branch |
| `feature/*` | Implementation branches |

## Merge Flow

1. Feature work in `feature/*` branch
2. PR into `develop` (requires QA evidence + tests)
3. Promotion MR from `develop` → `main`
4. Merge to `main` triggers Firebase App Distribution

## Quality Gates

Before merge to `develop`:
- Unit tests pass
- Coverage ≥ 90% (actual: 100%)
- QA screenshot evidence attached
- No unresolved blocker defects

Before release:
- SonarCloud quality gate passes
- `npm audit` reports 0 vulnerabilities
- Full QA use-case evidence package
- Demo captures ready

## Milestones

| Milestone | Scope | Status |
|-----------|-------|--------|
| M0 | Repository baseline | ✅ Done |
| M1 | Architecture skeleton | ✅ Done |
| M2 | Offline card rules | ✅ Done |
| M3 | Role use cases | ✅ Done |
| M4 | NFC + Silent Shield | ✅ Done |
| M5 | UI + Demo hardening | ✅ Done |

## Deliverables

- Source code repository (GitHub)
- Working app (no crashes in demo flows)
- Demo evidence (screenshots/video)
- Technical + non-technical documentation
- Presentation (UI/UX, design, construction, quality, deployment, security)
- APK via Firebase App Distribution

## Demo Readiness

- [x] NTAG215 tags prepared
- [x] Android device validated (ASUS ROG 9 FE)
- [x] Station register/top-up tested
- [x] Gate check-in tested
- [x] Terminal checkout tested
- [x] Insufficient balance tested
- [x] Scout inspection tested
- [x] Generic NFC read confirms encrypted payload
- [x] npm audit clean
