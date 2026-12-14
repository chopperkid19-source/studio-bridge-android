STUDIO BRIDGE v0.9 — NATIVE ANDROID ALPHA

This is a native Android application project. The app interface and WAV processing are
implemented in Java. It does not use a WebView to display the interface. The legacy HTML
and JavaScript assets are retained only as reference/migration material and are not loaded
by MainActivity.

Current features
- Native Android launcher activity and touch interface
- WAV file picker (PCM 16-bit mono/stereo input)
- Offline 3-band EQ, simple compressor, saturation, basic gate, peak limiter and output gain
- Processed WAV preview
- Export processed WAV
- Android share handoff for use with FL Studio Mobile

Build configuration
- Application ID: com.studiobridge.nativeapp
- Version: 0.9-mobile-handoff-alpha (versionCode 9)
- Minimum Android: 6.0 / API 23
- compileSdk / targetSdk: 35
- Android Gradle Plugin: 8.7.3
- Gradle: 8.9
- Java: 17

BUILD AN APK
See BUILD_ON_ANDROID.txt for the phone-only GitHub Actions build steps. The workflow is
provided in .github/workflows/android-apk.yml. It compiles a debug APK in the cloud and
publishes it as a downloadable workflow artifact.

STATUS / LIMITATIONS
This source package is not itself an APK. No APK is included and no build or physical-device
test has been performed yet. A successful GitHub Actions run is required to produce the APK.
The current app is an early alpha, not a finished DAW. MP3/AAC import, microphone recording,
live monitoring, multitrack editing, persistent project sessions, pitch correction, advanced
de-essing, reverb/delay and automatic FL Studio Mobile project editing are not implemented.

FL STUDIO MOBILE
Studio Bridge is a standalone companion app, not a third-party FL Studio Mobile plugin.
Use it to process and export a WAV, then import that WAV into FL Studio Mobile.
