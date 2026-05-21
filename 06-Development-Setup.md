# Development Setup

## Prerequisites

- Node.js (LTS)
- React Native CLI (not Expo)
- Android Studio with Android SDK
- Java Development Kit (JDK 17+)
- An NFC-capable Android device for real card testing
- NTAG215 NFC tags/cards

## Quick Start

```bash
# Clone the repository
git clone https://github.com/Schitzos/mbc-nfc.git
cd mbc-nfc

# Install dependencies
npm install

# Start Metro bundler
npm start

# Run on Android device (connected via USB with USB debugging enabled)
npm run android
```

## NFC Hardware Requirements

Real NFC operations require:
1. An Android device with NFC hardware
2. NFC enabled in device settings
3. Physical NTAG215 tags

The app shows clear guidance if NFC is unavailable or disabled. Without NFC hardware, you can still run the app but cannot perform card operations.

## Project Structure

```
src/
  app/              → App.tsx, navigation, providers, container (DI), services-contract
  domain/           → Business entities, policies, errors, factories, config (balance-limits)
  application/      → Use cases (7), DTOs, mappers
  infrastructure/   → NFC repo, codec, Silent Shield, SQLite ledger
  presentation/     → Screens (5), components (14+), stores, context, theme
  shared/           → Constants, utilities
```

## Key Configuration Files

| File | Purpose |
|------|---------|
| `babel.config.js` | Includes `react-native-reanimated/plugin` for animations |
| `index.js` | Buffer polyfill + reanimated import (must be first) |
| `android/app/src/main/AndroidManifest.xml` | NFC permissions and intent filters |
| `tsconfig.json` | TypeScript config with path aliases |
| `jest.config.js` | Test runner with 99%/99%/99%/96% coverage thresholds |
| `global.css` | NativeWind (Tailwind CSS) styles |

## Running Tests

```bash
# Run all tests
npm test

# Run tests with coverage
npm test -- --coverage

# Run specific test file
npm test -- --testPathPattern="simulation"

# Run tests for a specific domain
npm test -- --testPathPattern="check-out"
```

## Branch Strategy

| Branch | Purpose |
|--------|---------|
| `main` | Protected release branch — triggers Firebase App Distribution |
| `develop` | Integration branch |
| `feature/*` | Individual feature work |

### Workflow

1. Create `feature/your-feature` from `develop`
2. Implement and test (unit tests required for changed files)
3. Open PR to `develop`
4. QA validates with screenshot evidence
5. Merge to `develop`
6. When ready for release: promote `develop` → `main`

## Simulation Mode (Dev Only)

The Gate screen has a `SimulationModePanel` that only appears in `__DEV__` mode:
- Toggle simulation on/off
- Pick a past date and time via DateTimePicker
- Check-in writes `isSimulation=true` + selected timestamp to card
- Terminal detects simulation and skips balance deduction

This is useful for demoing the checkout fee calculation without waiting real parking duration.

## Environment Notes

- No `.env` file needed for core flows (offline-first)
- Demo AES key is bundled in the app for assessment purposes
- No backend API configuration required
- SonarCloud and Firebase credentials are configured as GitHub secrets (not in repo)
- `__DEV__` controls visibility of SimulationModePanel and NfcLogPanel

## Validated Device

- **ASUS ROG Phone 9 FE** (Android 14+)
- USB debugging enabled
- NFC enabled in settings
- NTAG215 tags for testing

## Troubleshooting

| Issue | Solution |
|-------|----------|
| NFC not detected | Ensure NFC is enabled in Android settings |
| Metro bundler crash | Clear cache: `npm start -- --reset-cache` |
| Build fails | Check JDK version (17+) and Android SDK |
| Crypto errors | Verify Buffer polyfill in `index.js` |
| Animation issues | Verify reanimated plugin in `babel.config.js` |
| Simulation not showing | Only visible in dev builds (`__DEV__` guard) |
