# 6. Development Setup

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

The app will show clear guidance if NFC is unavailable or disabled. Without NFC hardware, you can still run the app but cannot perform card operations.

## Project Structure

```
src/
  domain/         → Business entities and rules (no framework dependencies)
  application/    → Use cases and DTOs
  infrastructure/ → NFC, codec, encryption, SQLite implementations
  presentation/   → Screens, components, theme
  shared/         → Constants and utilities
```

## Key Configuration Files

| File | Purpose |
|------|---------|
| `babel.config.js` | Includes `react-native-reanimated/plugin` for animations |
| `index.js` | Includes Buffer polyfill for binary crypto operations |
| `android/app/src/main/AndroidManifest.xml` | NFC permissions and intent filters |
| `tsconfig.json` | TypeScript configuration |
| `jest.config.js` | Test runner configuration |

## Running Tests

```bash
# Run all tests
npm test

# Run tests with coverage
npm test -- --coverage

# Run tests for a specific file
npm test -- --testPathPattern="tariff"
```

## Branch Strategy

| Branch | Purpose |
|--------|---------|
| `main` | Protected release branch — triggers Firebase App Distribution |
| `develop` | Integration branch |
| `feature/*` | Individual feature work |

### Workflow

1. Create `feature/your-feature` from `develop`
2. Implement and test
3. Open PR to `develop`
4. QA validates with screenshot evidence
5. Merge to `develop`
6. When ready for release: promote `develop` → `main`

### Commit Convention

```
feat: add station top-up screen
fix: correct tariff rounding for partial hours
chore: update dependencies
docs: add architecture diagram
refactor: extract tariff calculator
test: add check-out edge cases
```

## Environment Notes

- No `.env` file needed for core flows (offline-first)
- Demo AES key is bundled in the app for assessment purposes
- No backend API configuration required
- SonarCloud and Firebase credentials are configured as GitHub secrets (not in repo)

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
