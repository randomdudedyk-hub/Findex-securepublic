# Findex security hardening notes

This branch carries a reviewable source patch for the Findex archive. The repository base currently contains only a README, so the patch is not applied to a complete application tree here.

## Changes

- Usage analytics defaults to off, including a one-time migration that clears the previous default-on setting for existing installs.
- Dwell consent is forced off immediately during startup, its cached consent marker is cleared, and the current preference is then reapplied after DataStore loads.
- Firebase Analytics follows the opt-in usage-statistics setting.
- Firebase Crashlytics automatic collection is disabled in the Android manifest; no crash-reporting opt-in UI is added here.
- Android app-data backup is disabled.
- Hardcoded release-signing password fallbacks are removed. Release signing requires configured credentials; debug builds do not require release signing credentials.

## Deliberately unchanged

- `android:usesCleartextTraffic="true"` remains because Findex supports HTTP WebDAV and local browser sharing. The local sharing server is plain HTTP and should only be used on a trusted network. A secure transport redesign is still needed.
- Broad storage, usage-stats and package-visibility permissions remain because they support core file-manager, storage-analysis and cleaner functions. They need a feature-by-feature review rather than blind removal.
- Feedback remains user-initiated and includes technical device details disclosed by the feedback flow.

## Validation and limitations

- The patch applies cleanly to the uploaded Findex source archive with `patch --dry-run -p1`.
- XML parsing and `bash -n build-release.sh` pass.
- Gradle compilation/tests could not run because the configured Gradle distribution could not be downloaded (`services.gradle.org` could not be resolved); no Android SDK is configured here.
- Android 9 runtime testing and native-library/third-party dependency audits remain outstanding.

This is a source-hardening change, not a security certification. Apply it to the matching Findex source version and complete build/device tests before release.
