# Findex security hardening patch

This branch contains a source patch for the uploaded Findex source archive. It does not contain the full application source tree because the repository's main branch currently contains only a README.

## Changes in the patch
- Usage analytics defaults to off.
- Existing installs have the old default-on analytics preference cleared once and must opt in again.
- Firebase Crashlytics automatic collection is disabled.
- Android app-data backup is disabled.
- Hardcoded release-signing password fallbacks are removed; release signing requires configured credentials.
- The usage-statistics description is updated.

## Deliberately unchanged
- `android:usesCleartextTraffic="true"` remains because Findex supports HTTP WebDAV and local browser sharing. The local sharing server is plain HTTP and should only be used on a trusted network. A secure transport redesign is still needed.
- Broad storage and package visibility permissions remain because they support core file-manager, storage-analysis and cleaner functions.
- Feedback remains user-initiated and includes technical device details disclosed by the form.

## Validation
- XML parsing passed.
- `bash -n build-release.sh` passed.
- Gradle tests/build could not run because this environment could not resolve `services.gradle.org` to download the configured Gradle distribution.
- Android 9 runtime testing and native-library/dependency audits remain outstanding.

The patch is not a security certification and must be applied to the matching Findex source version before building.
