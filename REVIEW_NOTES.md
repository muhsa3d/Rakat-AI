# Rakat AI source review

## What was checked
- Inspected the Kotlin activity, posture detector, manifest, Gradle configuration, resources, README, and GitHub Actions workflow.
- Added JVM unit tests for the detector's intended full-rak'ah sequence.
- Updated the GitHub Actions workflow to run unit tests before producing the debug APK.

## Important limitations / findings
- The detector uses gravity-vector wrist orientation plus gyroscope magnitude only. It cannot observe the user's full body; different postures may produce similar wrist orientations.
- Sitting and final tashahhud are represented by the same pose.
- Detection is foreground-only. Leaving the app pauses sensor collection.
- The app uses `FLAG_KEEP_SCREEN_ON`, which can increase battery use during prayer.
- The tests use synthetic, idealized vectors. They validate state-machine sequencing, not real-world posture recognition.
- This environment has Java but no Android SDK, no Gradle installation, and no configured Android build environment. Therefore no APK was built and no compilation or watch test is claimed.

## Next validation steps
1. Run the GitHub Actions `apk` workflow. It now runs `testDebugUnitTest` and then `assembleDebug`.
2. Install the resulting debug APK on the Galaxy Watch Ultra 2025.
3. Calibrate with the watch worn in the same position used during prayer.
4. Run repeated practice sessions and inspect the CSV logs before relying on the counter.
