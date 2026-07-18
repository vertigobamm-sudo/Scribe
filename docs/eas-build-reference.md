# EAS Build Reference — Scribes App

> Saved: 2026-07-18. For use when building and distributing the Scribes Android APK/AAB via EAS Build.

---

## What is EAS Build?

EAS (Expo Application Services) Build is Expo's cloud CI/CD service. It provisions a fully configured Linux environment with:
- Android SDK + Build Tools
- Java / JDK
- Node.js + pnpm/npm/yarn
- Gradle

Because the **entire build environment is cloud-hosted**, you trigger builds from this shell using the `eas` CLI — no local Android Studio or Android SDK is needed.

---

## This Project (Scribes)

| Field | Value |
|---|---|
| App name | Scribe — Writer |
| Slug | `mobile` |
| Android package | `com.primaloptima.scribe` |
| EAS Project ID | `66616e71-7d2f-49bf-adfd-06e7a573c833` |
| EAS owner account | `xyrvok` |
| EAS CLI version required | `>= 20.5.1` |
| App version | 2.0.0 (versionCode 2) |
| Location | `Scribes/artifacts/mobile/` |

---

## Prerequisites

### 1. Install EAS CLI
```bash
npm install -g eas-cli
# or
npx eas-cli --version  # use without global install via npx
```

### 2. Log in to Expo account
```bash
eas login
# Enter the credentials for the "xyrvok" account
```

### 3. Verify login
```bash
eas whoami
```

---

## Build Commands

All commands must be run from inside the mobile app directory:
```bash
cd Scribes/artifacts/mobile
```

### Build for testing (APK — sideloadable, no signing needed)
```bash
eas build --platform android --profile preview
```
- Output: `.apk` file
- Distribution: internal (no Play Store)
- Good for: manual device testing, sharing with testers

### Build development client (includes Expo dev tools)
```bash
eas build --platform android --profile development
```
- Output: `.apk` with expo-dev-client embedded
- Distribution: internal
- Good for: live development with `expo start`

### Build for production (AAB — Google Play Store)
```bash
eas build --platform android --profile production
```
- Output: `.aab` (Android App Bundle)
- Auto-increments build number
- Requires signing credentials managed by EAS

### Non-interactive (CI/scripting use)
```bash
eas build --platform android --profile preview --non-interactive
```

### Build locally (requires local Android SDK — NOT available in Replit)
```bash
eas build --platform android --local
```

---

## Current `eas.json` (Scribes/artifacts/mobile/eas.json)

```json
{
  "cli": {
    "version": ">= 20.5.1",
    "appVersionSource": "remote"   // version tracked on Expo servers
  },
  "build": {
    "development": {
      "developmentClient": true,   // embeds expo-dev-client
      "distribution": "internal"   // APK, no Play Store
    },
    "preview": {
      "distribution": "internal"   // APK, no Play Store
    },
    "production": {
      "autoIncrement": true        // auto-bumps versionCode on each build
    }
  },
  "submit": {
    "production": {}
  }
}
```

### Force APK output on preview (instead of AAB)
Add `"buildType": "apk"` to the android section:
```json
"preview": {
  "distribution": "internal",
  "android": {
    "buildType": "apk"
  }
}
```

---

## Build Output Types

| Profile | Output | Signed? | Use For |
|---|---|---|---|
| `development` | `.apk` | Debug signature | Dev testing with expo-dev-client |
| `preview` | `.apk` | Ad-hoc / debug | Sideload on device, share with testers |
| `production` | `.aab` | Release (keystore) | Google Play Store submission |

---

## Useful CLI Commands

```bash
# List all builds for this project
eas build:list

# View a specific build (opens in browser)
eas build:view

# Download the last build artifact
eas build:download

# Cancel a running build
eas build:cancel

# Check build status
eas build:list --platform android --status in-progress

# Submit to Play Store (after production build)
eas submit --platform android

# Configure project for EAS (first-time setup)
eas build:configure
```

---

## Custom Builds (Advanced — Pure Native Android / Kotlin)

For **pure native Kotlin** projects (no Expo/React Native), EAS supports fully custom build pipelines via YAML config files. This overrides the default React Native pipeline entirely.

### How it works

1. Add a `config` key to the build profile in `eas.json` pointing to a YAML file
2. The YAML file defines the exact steps EAS runs in the cloud machine
3. EAS still provides the Android SDK environment — you just control what runs

### eas.json (custom profile)
```json
{
  "build": {
    "native-debug": {
      "android": {
        "config": ".eas/build/native-android-debug.yml",
        "credentialsSource": "local"
      }
    },
    "native-release": {
      "android": {
        "config": ".eas/build/native-android-release.yml",
        "credentialsSource": "local"
      }
    }
  }
}
```

### YAML config structure (`.eas/build/native-android-debug.yml`)
```yaml
build:
  name: Build Native Android Debug APK
  steps:
    - eas/checkout                    # clones the repo into the build environment

    - run:
        name: Make gradlew executable
        command: chmod +x ./gradlew   # always needed; git doesn't preserve +x

    - run:
        name: Build Debug APK
        command: ./gradlew assembleDebug

    - eas/upload_artifact:            # uploads artifact to EAS servers for download
        name: Upload Debug APK
        inputs:
          path: app/build/outputs/apk/debug/app-debug.apk
```

### YAML config for release (with signing)
```yaml
build:
  name: Build Native Android Release APK
  steps:
    - eas/checkout

    - run:
        name: Decode keystore
        command: echo "$KEYSTORE_BASE64" | base64 -d > app/release.keystore

    - run:
        name: Make gradlew executable
        command: chmod +x ./gradlew

    - run:
        name: Build Release APK
        command: |
          ./gradlew assembleRelease \
            -Pandroid.injected.signing.store.file=release.keystore \
            -Pandroid.injected.signing.store.password="$KEYSTORE_PASSWORD" \
            -Pandroid.injected.signing.key.alias="$KEY_ALIAS" \
            -Pandroid.injected.signing.key.password="$KEY_PASSWORD"

    - eas/upload_artifact:
        name: Upload Release APK
        inputs:
          path: app/build/outputs/apk/release/app-release.apk
```

### Built-in EAS step functions (prefix: `eas/`)

| Function | Purpose |
|---|---|
| `eas/checkout` | Clones the source repository |
| `eas/upload_artifact` | Uploads a file to EAS for download |
| `eas/install_node_modules` | Runs `npm install` / `yarn` / `pnpm install` |
| `eas/prebuild` | Runs `expo prebuild` (generates native Android/iOS folders) |
| `eas/build_react_native_app` | Full React Native build pipeline |
| `eas/run_gradle` | Runs a Gradle task with EAS-managed credentials |
| `run:` | Executes arbitrary shell commands (most flexible) |

### Passing secrets/env vars to YAML steps

Set them as EAS Secrets (in the Expo dashboard or via CLI) then reference in YAML:
```bash
eas secret:create --scope project --name KEYSTORE_BASE64 --value <base64>
eas secret:create --scope project --name KEYSTORE_PASSWORD --value <pass>
```

```yaml
- run:
    name: Use secret
    command: echo "Secret available as $KEYSTORE_BASE64"
    env:
      KEYSTORE_BASE64: ${{ eas.env.KEYSTORE_BASE64 }}
```

### Minimal `app.json` required for any EAS project (even pure native)
EAS CLI reads `app.json` to identify the project. Minimum required fields:
```json
{
  "expo": {
    "name": "MyApp",
    "slug": "my-app",
    "android": {
      "package": "com.example.myapp"
    },
    "extra": {
      "eas": {
        "projectId": "<your-project-id>"
      }
    }
  }
}
```

---

## Credentials Management

| Mode | How it works |
|---|---|
| `credentialsSource: "remote"` (default) | EAS manages your keystore securely in the cloud |
| `credentialsSource: "local"` | You provide your own keystore; EAS reads it from `credentials.json` |
| `withoutCredentials: true` | Skip signing entirely (debug/unsigned APK) |

For the Scribes `preview` profile, EAS handles signing internally (debug key). For `production`, EAS generates and manages a release keystore unless you opt into local credentials.

---

## Quick Reference: Build Scribes APK Right Now

```bash
cd Scribes/artifacts/mobile

# Make sure you're logged in
eas whoami

# Build a sideloadable APK (no Play Store, no release key needed)
eas build --platform android --profile preview

# After build completes, download the APK
eas build:download
```

The build takes ~5-15 minutes. EAS prints a URL to monitor progress. The APK is available to download from the Expo dashboard or via `eas build:download`.

---

## References

- [EAS Build docs](https://docs.expo.dev/build/introduction/)
- [eas.json configuration](https://docs.expo.dev/build/eas-json/)
- [Custom builds get started](https://docs.expo.dev/custom-builds/get-started/)
- [Custom build schema](https://docs.expo.dev/custom-builds/schema/)
- [Custom build functions](https://docs.expo.dev/custom-builds/functions/)
- [Android build reference](https://docs.expo.dev/build-reference/android-builds/)
- [Build APKs](https://docs.expo.dev/build-reference/apk/)
- [EAS custom builds example repo](https://github.com/expo/eas-custom-builds-example)
