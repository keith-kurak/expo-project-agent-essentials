# expo-project-agent-essentials

All the stuff I consider important when setting up an Expo project.

This repo is a reference for agents. In a new Expo project, tell the agent:

> Apply the defaults from `~/github/expo-project-agent-essentials`. Follow its `SETUP.md`.

## What you get

- **EAS Build and EAS Update**, with `runtimeVersion` policy `appVersion`
- **Bundle IDs**: `com.keithkurak.<slug>`
- **App variants**: development (default), preview, production. Set by `APP_VARIANT`. Each variant has its own bundle ID suffix (`.dev`, `.preview`) and name under the icon (`<ABBR>-DEV`, `<ABBR>-PREVIEW`).
- **eas.json profiles**: `development`, `development-simulator`, `preview`, `production`
- **EAS workflows**
  - Push to `main` → Android preview build or update. Changes only in hidden folders do not trigger it.
  - PR → publish an update and comment with a QR code
  - Manual → iOS simulator + Android device development builds
- **Agent skills** for the EAS cloud simulator
  - `eas-sim-dev`: develop on an iOS cloud simulator with Metro, driven by agent-device
  - `eas-sim-verify-pr-ios`: validate a PR on iOS, comment with a link to the run
  - `eas-sim-preview-link`: comment an iOS web preview link on a PR
  - `eas-sim-verify-pr-android`: on-demand PR validation on Android, comment with a link to the run
- **README format**: description, start the dev server, features (short bullets), TODO (next major goals)

## Layout

| Path | Contents |
| --- | --- |
| `SETUP.md` | Step-by-step instructions for the agent |
| `templates/` | `app.config.js`, `eas.json`, `README.md`, `.eas/workflows/` |
| `skills/` | Skills to copy into the project's `.agents/skills/` |

## Sources

- App variants: from `pancake-theory`, but with development as the default and `appVersion` runtime policy
- Simulator scripts: from the `eas-sim-dev` skill in `ff4-free-enterpriser`
- PR validation flow: from the `agent-verify` workflow in `pancake-theory`

## Build efficiency and caching

This template turns on every build-speed and download-size mechanism that Expo and EAS provide.
Install the config plugin first: `npx expo install expo-build-properties`.

### Set in `eas.json` (`base` profile, inherited by all profiles)

| Variable | Effect |
| --- | --- |
| `EAS_USE_CACHE=1` | Restores and saves the ccache (C/C++ compiler cache) on each EAS build. |
| `EXPO_USE_ANDROID_PRECOMPILED_HEADERS=1` | Enables precompiled headers (PCH) for Android native C++ builds. Experimental. |
| `EAS_UPDATE_EXPERIMENTAL_UPLOAD_EMBEDDED_BUNDLE=1` | Uploads the embedded JS bundle after the build, so the first EAS Update on a fresh install can be a bundle patch. Required on SDK 55–57. On SDK 58 and later, this is the default (`EAS_UPDATE_UPLOAD_EMBEDDED_BUNDLE=0` disables it). |

The embedded bundle upload only happens when the profile sets a `channel`. It is skipped for development builds and iOS Simulator builds. Check uploads with `eas update:embedded:list`.

To control the ccache direction separately, use `EAS_RESTORE_CACHE` and `EAS_SAVE_CACHE` (`1` or `0`). These override `EAS_USE_CACHE`. If builds run under a shared account (access token, GitHub Actions), consider `EAS_RESTORE_CACHE=0` and `EAS_SAVE_CACHE=1` on `production`, so production builds only save clean caches.

### Set in `app.json` (`expo-build-properties`)

| Option | Effect |
| --- | --- |
| `android.usePrecompiledHeaders: true` | Same as `EXPO_USE_ANDROID_PRECOMPILED_HEADERS`, but also applies to local builds. Experimental; may not work with all native libraries. |
| `ios.ccacheEnabled: true` | Enables ccache for iOS C++ compilation (local and EAS). |

### Enabled by default (no config needed; do not turn off)

- **EAS npm cache server** for JS dependencies (npm and Yarn 2+). Yarn 1 needs a [workaround](https://docs.expo.dev/build-reference/npm-cache-with-yarn/). Disabled by `EAS_BUILD_DISABLE_NPM_CACHE=1`.
- **EAS Maven cache server** for Android dependencies. Disabled by `EAS_BUILD_DISABLE_MAVEN_CACHE=1`.
- **EAS CocoaPods cache server** for iOS dependencies. Bypassed if you add your own `.netrc` or `.curlrc`. Disabled by `EAS_BUILD_DISABLE_COCOAPODS_CACHE=1`.
- **Precompiled Expo Modules**: Android since SDK 53, iOS since SDK 56. Do not add modules to `expo.autolinking.*.buildFromSource` unless you change their native code.
- **Precompiled React Native**: keep `buildReactNativeFromSource` at `false` (the default).
- **Bundle patches between updates (bsdiff)**: default in SDK 56 and later. On SDK 55, set `expo.updates.enableBsdiffPatchSupport: true`.

### Optional

- **Custom cache paths**: `cache.paths` in a build profile saves and restores more files. Caching `./ios/Podfile.lock` gives deterministic pods, but can cause build errors that need a cache reset (change `cache.key`).
- **EAS Workflows**: build jobs with custom `steps` must add `eas/restore_build_cache` before `eas/build` and `eas/save_build_cache` after it. Custom builds (`.eas/build/*.yml`) need the same steps.

Sources: [Caching](https://docs.expo.dev/build-reference/caching/), [Bundle diffing](https://docs.expo.dev/eas-update/bundle-diffing/), [Precompiled Expo Modules](https://docs.expo.dev/guides/prebuilt-expo-modules/), [expo-build-properties](https://docs.expo.dev/versions/latest/sdk/build-properties/).
