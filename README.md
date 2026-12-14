# VideoBrowser

VideoBrowser is a lightweight Android browser focused on speed, control of tabs, and clear access to online video content.

## Project status
- Current verified release: v1.0.5
- Target device: Samsung Galaxy S23 Ultra
- Deployment: sideloaded private build, not Google Play
- Status: build produced successfully, APK released, and app installed on the connected S23 device

## Highlights
- Fixed the switch button to rotate orientation exactly like the proven CXWebView implementation.
- Expanded the URL bar to consume available screen width and reorganized the controls into a Chrome-inspired dark layout.
- Kept the screen awake during fullscreen video playback and while the WebView is displaying media content.
- Added an internal ad-redirect recovery mechanism that returns the user to the original video page when a quick redirect to an ad or popup occurs.
- Updated the browser UI and release metadata for the current build.

## Technical baseline
- Kotlin + Jetpack Compose
- Android Gradle Plugin 8.7.3
- Gradle 8.9
- JDK 17
- compileSdk 36
- targetSdk 36
- minSdk 33

## Notes
This repository follows the technical specification prepared for VideoBrowser and implements a functional browser scaffold with a Compose-based UI, tab state, quick navigation, and WebView rendering. The architecture is aligned with the broader concept described in the documentation: a browser engine abstraction, privacy-first web access, and a future path toward stronger ad-blocking and direct-video extraction.

## Release
The current APK release is published to the GitHub Releases page for this repository.

## Build and install
```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
export ANDROID_HOME=/home/ivar/Android/Sdk
./gradlew assembleRelease
adb install -r app/build/outputs/apk/release/app-release.apk
```

---

## Technické informace

_Doplněno při auditu dokumentace 2026-12-14 (automaticky ověřeno ze stromu repozitáře, jazyků a workflow). Původní text výše zůstal zachován._

- **Repozitář:** [RaviSileb/VideoBrowser](https://github.com/RaviSileb/VideoBrowser) · viditelnost PUBLIC · poslední push 2026-12-09
- **Jazyky:** Kotlin 31147 B
- **Velikost:** 20 souborů · 10 commitů (včetně datových snapshotů, pokud jde o datový repo)
- **CI:** žádný GitHub Actions workflow v repu

### Struktura

```text
.gitignore
README.md
app
build.gradle.kts
gradle.properties
gradle
gradlew
gradlew.bat
settings.gradle.kts
```

### Build a spuštění

```bash
./gradlew assembleDebug   # debug APK (případně modul dle struktury repa)
./gradlew testDebugUnitTest
```
Instalace na zařízení: `adb install -r app/build/outputs/apk/debug/app-debug.apk` (cestu ověř podle modulu).

### Testy

V repu je 2 testovacích souborů. Spuštění: `./gradlew testDebugUnitTest` (unit) a dle potřeby `connectedDebugAndroidTest`.

### Konfigurace a bezpečnost

Tajné hodnoty (API klíče, hesla, signing) nikdy nepatří do gitu — používej proměnné prostředí, `.env` mimo repo (vzor `.env.example`, pokud existuje), GitHub Secrets v CI a na Androidu Android Keystore. Konkrétní proměnné hledej v konfiguračních souborech repa.

### Související repozitáře

Přehled všech repozitářů účtů IvarBeIis a RaviSileb, srovnání vývoje a kuchařka: [RaviSileb/seznam_repo](https://github.com/RaviSileb/seznam_repo).
