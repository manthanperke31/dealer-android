# Dealer handover check on Android

Confirms the buyer at vehicle handover. Written in Kotlin, targeting Android.

Sales staff capture a selfie and match it to the ID from the finance paperwork.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Getting started

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Notes

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

## Related

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

Small PRs welcome. Nothing here is set in stone.
