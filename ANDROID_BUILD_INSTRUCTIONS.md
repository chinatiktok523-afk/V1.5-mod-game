# Apex Dropzone: World Simulator — Hardware-Accelerated Offline Android APK Guide

## Automated GitHub Actions APK Workflow
Pushing to `main` or `master` (or triggering **Actions -> Convert Game to Offline Hardware-Accelerated Android APK -> Run workflow**) builds and uploads:
- **`ApexDropzone-Offline-HardwareAccelerated-Release.apk`** — Signed Release APK ready for direct Android installation (SDK 24+ / target SDK 36).
- **`ApexDropzone-Offline-HardwareAccelerated-Debug.apk`** — Debug APK build for ADB/USB testing.

---

## Hardware Acceleration, FPS Optimization & Offline Packaging
1. **Hardware Acceleration**:
   - `AndroidManifest.xml` enables `android:hardwareAccelerated="true"` on both `<application>` and `<activity>`.
   - `MainActivity.java` forces `FLAG_HARDWARE_ACCELERATED`, `WebSettings.RenderPriority.HIGH`, `OVER_SCROLL_NEVER`, and `View.LAYER_TYPE_HARDWARE`.
   - `engine.ts` initializes WebGL2 with `powerPreference: 'high-performance'`, GPU adapter telemetry, and paced shadow-map updates (`shadowPaceFrame`).
2. **FPS Optimization**:
   - `android/app/build.gradle` configures `noCompress` for `.mp4`, `.mp3`, `.png`, `.jpg`, `.jpeg`, `.webp`, `.wasm`, and `.json` so offline videos and sound effects stream instantly without APK decompression stalls.
   - `computeOptimalPixelRatio` caps mobile/Android GPU fill-rate cleanly and dynamically steps down pixel ratio & bloom pass when frame times tighten (`adaptiveTier`).
3. **100% Offline Play**:
   - `npm run cap:sync` compiles the Vite production bundle (zero external CDN or AI API calls) and copies every local `.mp4` video, `.mp3` audio clip, image, and 3D world module directly into `android/app/src/main/assets/public/`.
   - Dual-layer `localStorage` + `IndexedDB` (`src/game/offlineStorage.ts`) saves all progression offline across restarts.

---

## Rebuilding the APK Locally
Prerequisites: **Node.js 22+**, **Java 21**, and **Android SDK (Platform 36 / Build-Tools 36.0.0)**.

```bash
npm install
npm run cap:sync
cd android && ./gradlew assembleRelease assembleDebug
```
