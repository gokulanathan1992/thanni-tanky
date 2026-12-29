# Welcome to your Expo app 👋

This is an [Expo](https://expo.dev) project created with [`create-expo-app`](https://www.npmjs.com/package/create-expo-app) and migrated from Firebase Studio (Project IDX) to Google Antigravity.

## Get started

### Antigravity Remote Agents

Environment setup is configured in `.agents/environment.json`, which installs dependencies automatically (`npm ci --no-audit --no-fund`) and starts the **Expo Web** dev server (`http://localhost:8081`) in a background terminal tab in every new cloud session. Workspace conventions and verification commands live in `AGENTS.md`.

### Local development (Antigravity IDE / terminal)

Install dependencies:

```bash
npm ci
```

You can also use the **Run and Debug** menu (`.vscode/launch.json`) to launch Expo Web, Android, iOS, or all platforms.

#### Web

```bash
EXPO_USE_FAST_RESOLVER=1 npm run web -- --port 8081
```

To build a static production web bundle:

```bash
EXPO_USE_FAST_RESOLVER=1 npx expo export --platform web
```

#### Android / iOS

```bash
EXPO_USE_FAST_RESOLVER=1 npm run android
# or
EXPO_USE_FAST_RESOLVER=1 npm run ios
```

Add `-- --tunnel` if connecting from a physical device over a tunnel (via `@expo/ngrok`, already included in `package.json`).

In the output of this command, you'll find options to open the app in a:

- [development build](https://docs.expo.dev/develop/development-builds/introduction/)
- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- [Expo Go](https://expo.dev/go), a limited sandbox for trying out app development with Expo

You'll also find options to open the app's developer menu, reload the app, and more.

## Checks

```bash
npx tsc --noEmit
npm run lint
```

You can start developing by editing the files inside the **app** directory. This project uses [file-based routing](https://docs.expo.dev/router/introduction).

## Learn more

To learn more about developing your project with Expo, look at the following resources:

- [Expo documentation](https://docs.expo.dev/): Learn fundamentals, or go into advanced topics with our [guides](https://docs.expo.dev/guides).
- [Learn Expo tutorial](https://docs.expo.dev/tutorial/introduction/): Follow a step-by-step tutorial where you'll create a project that runs on Android, iOS, and the web.

## Join the community

Join our community of developers creating universal apps.

- [Expo on GitHub](https://github.com/expo/expo): View our open source platform and contribute.
- [Discord community](https://chat.expo.dev): Chat with Expo users and ask questions.
