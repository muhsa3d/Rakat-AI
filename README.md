# Rakat AI (MVP, untested on hardware)

## Build
- Android Studio: open this folder, use Gradle 8.13 and JDK 17, install SDK 36.
  Then Build > Build APK(s). The debug APK is signed with a debug key and installs as is.
  For your own key: Build > Generate Signed App Bundle / APK.
- Without a PC IDE: push this folder to GitHub, run the "apk" action, download the artifact.

## Install on the watch
1. Settings > About watch > Software information: tap Software version 5 times.
2. Settings > Developer options: enable ADB debugging and Wireless debugging.
3. Same Wi-Fi: `adb pair IP:PAIR_PORT`, `adb connect IP:PORT`, `adb install app-debug.apk`.

## Use
Calibrate all 5 postures with the watch on the same wrist and position as in prayer.
Repeat 3 times. Then choose a prayer. +1 / -1 need a long press.
Disable wrist/palm gestures that turn the screen off, or use Water Lock, and check the app is
still in front afterwards. Leaving the app pauses detection (tap Resume; this restarts the current rak'ah).

## Testing
Practise outside real prayer first. Turn test mode on. Test each prayer at least 10 times,
slow and fast, plus non-prayer movement (walking, sitting, picking things up).
Correct every error immediately: +1 = missed rak'ah, -1 = false positive.
Miss rate = manual_plus / true rak'ahs. False positive rate = manual_minus / auto_count.
Logs: `adb pull /sdcard/Android/data/com.rakat.ai/files/`
Confidence is an angle-match score, not a probability of being correct.

## Improving detection (Detector.kt)
- Too many misses: lower the 0.5 confidence threshold or 900 ms hold time.
- False counts: raise them, or lower the gyro limit (0.8 rad/s).
- Ruku/sitting or standing/itidal look alike: compare their vectors in calibration.csv.
- Next signals: linear acceleration for the descent into sujud, barometer for height change.
- ML: only after ~30+ labelled sessions from several people; train a small windowed
  classifier, compare on held-out people, keep the state machine around it.

## Limits
A wrist sensor cannot see the whole body. Similar arm positions can be confused.
Joining late, extra sujud (e.g. tilawah or sahw) and interruptions can upset the count.
