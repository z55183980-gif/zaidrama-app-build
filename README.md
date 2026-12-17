# ZaiDrama app build runner

This public repository hosts signed client builds and update-feed publishers for ZaiDrama (iOS, macOS Electron, Windows Electron, Desktop Web Bundle OTA, and Android APK + update manifest). Workflows check out only the required subdirectories from the private `z55183980-gif/zaidrama` repository using a read-only deploy key (`SOURCE_DEPLOY_KEY`). Source code, signing material, and raw build logs are never published here; failure diagnostics are encrypted to `DIAGNOSTICS_PUBLIC_CERT` and retained for one day. The protected `appstore` environment permits only `main`.

## Required `appstore` environment configuration

- **Source & diagnostics**: `SOURCE_DEPLOY_KEY` (secret), `DIAGNOSTICS_PUBLIC_CERT` (var)
- **Cloudflare R2 (`https://dl.zaidrama.com`)**: `R2_ENDPOINT`, `R2_BUCKET`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`
- **Update manifest Ed25519 signing**: `SPARKLE_PRIVATE_KEY` (shared Ed25519 private seed used to sign `latest.yml.sig`, `latest-mac.yml.sig`, `web/manifest.json.sig`, and `android/latest.json`)
- **Apple (iOS + macOS)**: `APPSTORE_ISSUER_ID`, `APPSTORE_API_KEY_ID`, `APPSTORE_API_PRIVATE_KEY`, plus iOS signing (`IOS_*`) and macOS Developer ID (`MACOS_DEVELOPER_ID_P12_*`)
- **Windows code signing**: `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, Azure Trusted Signing vars (`AZURE_TRUSTED_SIGNING_*`)
- **Android release signing**: `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEY_ALIAS`, `ANDROID_STORE_PASSWORD`, `ANDROID_KEY_PASSWORD` (secrets), `ANDROID_CERT_SHA256` (var)

## iOS (`ios.yml`)

Dispatch `ios.yml` on `main` with a full 40-character `source_sha` (any branch commit of the private source):

- `upload_testflight` off, `ui_preview` off: regenerate and verify the Xcode project, compile for simulator, and run XCTest.
- `upload_testflight` on: the above, then sign, archive, upload to TestFlight, and distribute to `TESTFLIGHT_GROUPS` (empty = all groups).
- `ui_preview` on: sign and upload immediately without running tests (for visual inspection; not a release candidate).

Build numbers start at `100.x.y` (above retired Expo builds). The marketing version is read from `MARKETING_VERSION` in `ios/ZaiDrama.xcodeproj` (currently `2.0.1`) and can be overridden via `IOS_NATIVE_MARKETING_VERSION`.

## Desktop installers — Windows (`windows.yml`) & macOS (`macos.yml`)

ZaiDrama desktop uses **Electron** (`desktop/electron/` in the private repository) with bundled frontend assets (`resources/web`) and `electron-updater` over Cloudflare R2 (`https://dl.zaidrama.com/`).

- **`windows.yml`** (`workflow_dispatch`, `mode = qa | release`): builds `frontend/dist` + Electron shell, runs Vitest + Playwright smoke tests, packages NSIS installer (`ZaiDrama-Setup-<version>.exe`), Azure-signs in `release` mode, generates Ed25519-signed `latest.yml` + `latest.yml.sig`, and uploads versioned files + live feed to `https://dl.zaidrama.com/windows/`.
- **`windows-store.yml`** (`workflow_dispatch`, `mode = qa | release`): builds `frontend/dist` + Electron shell, runs Vitest, and packages an unsigned Microsoft Store AppX/MSIX (`ZaiDrama-Store-<version>-x64.appx` + `.sha256`) as a workflow artifact for Partner Center upload without publishing to R2 `windows/latest.yml`.
- **`macos.yml`** (`workflow_dispatch`, `mode = qa | release`): builds universal (arm64 + x64) Electron `.dmg` and `.zip`, signs with Developer ID and notarizes via App Store Connect API in `release` mode, generates Ed25519-signed `latest-mac.yml` + `latest-mac.yml.sig`, and publishes to `https://dl.zaidrama.com/macos/`.
- In `release` mode, `source_sha` must match the current private `main`. `qa` mode runs unsigned / ad-hoc builds and does not publish to R2.
- Only run `windows.yml` / `macos.yml` when `desktop/electron/` shell code or Electron version changes. Pure frontend updates ship via Web Bundle OTA below.

## Desktop Web Bundle OTA (`web-bundle.yml`)

- Triggered automatically via `repository_dispatch` (`desktop-web-bundle-release`) from `ourzai-platform/.github/workflows/release.yml` whenever `zaidrama` deploys a commit affecting `frontend/` (or web-bundle inputs), or manually via `workflow_dispatch` (`mode = qa | release`).
- Checks out the exact `source_sha` (verifying ancestry on `main`), builds `frontend/dist`, runs `desktop/electron/scripts/pack-web-bundle.mjs`, Ed25519-signs `manifest.json` -> `manifest.json.sig`, and atomically publishes to `https://dl.zaidrama.com/web/`:
  1. `web/web-<bundleId>.tar.gz` (`Cache-Control: public, max-age=31536000, immutable`)
  2. `web/manifest.json.sig` and `web/manifest.json` (`Cache-Control: no-cache, no-store, must-revalidate`)
- `minShellVersion` defaults to `desktop/electron/package.json`'s `minWebBundleShellVersion` (falling back to `version`), so bumping shell `version` on `main` does not lock existing desktop installations out of frontend OTA.
- Pause auto-OTA without blocking manual runs via repo variable `AUTO_WEB_BUNDLE=false`.

## Android APK build & release (`android.yml`)

- End-to-end `workflow_dispatch` on `main` (`source_sha`, `mode = qa | release`, `publish_r2`, and localized release notes).
- Checks out `/android/` from `z55183980-gif/zaidrama`, parses `versionName` and `versionCode` from `android/app/build.gradle.kts`, runs `./gradlew :app:testDirectDebugUnitTest`, and builds `:app:assembleDirectRelease`.
- In `release` mode, decodes `ANDROID_KEYSTORE_BASE64` from the `appstore` environment, signs the APK, verifies the `apksigner` SHA-256 certificate digest against `ANDROID_CERT_SHA256`, uploads `ZaiDrama-<version>.apk` and `.sha256` to `https://dl.zaidrama.com/android/<version>/`, signs `android-latest.json` with `SPARKLE_PRIVATE_KEY`, publishes `android/<version>/latest.json` + `android/latest.json` to Cloudflare R2 with byte-level live verification, and mirrors `android-latest.json` to the latest GitHub Release.
- In `release` mode, `source_sha` must match the current private `main`. `qa` mode runs tests and an unsigned release build without publishing to R2.

## Android update manifest (`android-update.yml`)

- Fallback manifest-only `workflow_dispatch` with `version`, `build`, optional `apk_url` (defaults to and must equal `https://dl.zaidrama.com/android/<version>/ZaiDrama-<version>.apk`), and localized release notes, for republishing `android/latest.json` without rebuilding the APK.
- Downloads and verifies `<apk_url>` against `<apk_url>.sha256`, signs the update manifest with `SPARKLE_PRIVATE_KEY` using `android/scripts/make_update_manifest.py`, publishes to Cloudflare R2 primary feed (`android/<version>/latest.json` immutable + `android/latest.json` no-cache) with byte-for-byte live verification, and mirrors `android-latest.json` to the latest GitHub Release as a fallback feed.

---

> Note: This repository was named `zaidrama-ios-build` until 2026-12-02; GitHub redirects the old URLs, which older shipped clients may still reference as a fallback. Keep this repository public and never create a new repository with the old name.
