# Workspace Instructions

This repository (`thanni-tanky`) is an Expo React Native app migrated from Firebase Studio (Project IDX) to Google Antigravity.

## Stack

- **Framework**: Expo SDK 54 (`expo ~54.0.13`), `expo-router ~6.0.11`, React `19.1.0`, React Native `0.81.4`, `react-native-web ~0.21.0`
- **Language & Quality**: TypeScript `~5.9.2` (strict mode), ESLint 9 flat config (`eslint-config-expo`)
- **Experiments enabled** (in `app.json`): `typedRoutes: true`, `reactCompiler: true`, `newArchEnabled: true`
- **Web output**: static rendering (`web.output: "static"`)

## Project Layout

- `app/_layout.tsx` — Root Expo Router stack layout
- `app/index.tsx` — Home screen route (`/`)
- `assets/images/` — App icons, splash screen, and static images
- `app.json` — Expo app configuration
- `tsconfig.json` — TypeScript config extending `expo/tsconfig.base`
- `eslint.config.js` — ESLint 9 flat config
- `.agents/environment.json` — Antigravity Remote Agents setup & background terminal config
- `.vscode/launch.json` — Run & Debug presets for local Antigravity IDE / VS Code
- `.vscode/extensions.json` — Recommended extensions (`expo.vscode-expo-tools`, `msjsdiag.vscode-react-native`)

## Environment Variables

- `EXPO_USE_FAST_RESOLVER=1` — Carried over from the original `.idx/dev.nix` for faster Metro module resolution.

## Commands

- Install dependencies (idempotent): `npm ci --no-audit --no-fund`
- Start web dev server: `BROWSER=none EXPO_USE_FAST_RESOLVER=1 npm run web -- --port 8081`
- Start all platforms (interactive): `EXPO_USE_FAST_RESOLVER=1 npm start`
- Start Android: `EXPO_USE_FAST_RESOLVER=1 npm run android` (requires a local Android emulator/device or Expo Go)
- Start iOS: `EXPO_USE_FAST_RESOLVER=1 npm run ios` (requires macOS Simulator or Expo Go)
- Type check: `npx tsc --noEmit`
- Lint: `npm run lint`
- Static web production build: `EXPO_USE_FAST_RESOLVER=1 npx expo export --platform web`

## Notes

- Run `npx tsc --noEmit` and `npm run lint` before finalizing code changes.
- In Antigravity Remote Agents cloud environments, no Android emulator or iOS simulator is available; verify UI changes via the Expo web dev server or `npx expo export --platform web`.
- `package.json` still lists a `reset-project` script referencing `./scripts/reset-project.js`, which was already removed in the initial app commit (`a520a4f`). Do not run it unless recreating that script.
- There are no Firebase SDK dependencies or `firebase.json` services in this repo yet. Add the Firebase plugin/CLI and store any credentials via Antigravity environment secrets rather than committing them.
