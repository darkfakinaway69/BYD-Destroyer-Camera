## BYD Destroyer 05 Suite

Apps, [Morphe](https://morphe.software) patches, and tools made to work together on BYD Destroyer 05 (DiLink) head units without Google services:

**Apps**
- **[BYD Destroyer Assistant](https://github.com/darkfakinaway69/BYD-Destroyer-Assistant)** — A Gemini voice assistant overlay using your own API key, with custom themes (default **Dusty Nebula**), permanent bubble mode, wake word support, and hands-free car & camera control.
- **[BYD Destroyer Services](https://github.com/darkfakinaway69/BYD-Destroyer-Services)** — Background service that reads live car data and **integrates climate control into BYD Destroyer Assistant's voice commands**. It also powers **real-time battery, fuel, and range estimates inside the patched Google Maps Automotive** EV/Hybrid planner and Car info live card, plus home screen widgets for car status, tyres, levels, and fuel use.
- **[BYD Destroyer Camera](https://github.com/darkfakinaway69/BYD-Destroyer-Camera)** — Pixel Camera-based app for taking photos, Night shots, videos, and time lapses for fun (not intended for continuous dashcam security recording), with HDR, 22 color palettes, and voice control via BYD Destroyer Assistant.
- **[BYD Destroyer Launcher](https://github.com/darkfakinaway69/BYD-Destroyer-Launcher)** — A Material 3 home screen with widgets, a floating dock, and an apps list, with car cards from BYD Destroyer Services.

**Morphe Patches**
- **[Google Maps Automotive](https://github.com/darkfakinaway69/google-maps-automotive-for-byd-destroyer)** — MicroG-RE & Android 10 support, EV/Hybrid battery & fuel planner, 3D vehicle icon, voice engine, Now playing & Car info live cards, and BYD Destroyer Assistant button integration.
- **[YouTube Music & Spotify](https://github.com/darkfakinaway69/ytmusic-spotify-for-byd-destroyer)** — Adds Now playing live card & lyrics support for the patched Google Maps Automotive, and BYD Destroyer Assistant autoplay integration for BYD head units.
- **[Files by Google](https://github.com/darkfakinaway69/files-by-google-for-byd-destroyer)** — MicroG-RE, Android 10, and USB drive support for Files by Google on DiLink head units.
- **[Files (DocumentsUI)](https://github.com/darkfakinaway69/documentsui-for-byd-destroyer)** — Runs Google's Files (DocumentsUI) on Android 10 BYD head units with internal storage, Downloads, SD card, and USB drive support.

**Tools**
- **[LiveKit wake word maker](https://github.com/darkfakinaway69/livekit-wakeword-maker)** — Generates custom on-device `.onnx` wake word models on your own Windows PC, free, for BYD Destroyer Assistant 1.1.12 and newer. An NVIDIA graphics card is recommended; without one it takes many hours.

---

# BYD Destroyer Camera

A camera for BYD head units (DiLink 3.0, Android 10), made from Google's Pixel Camera 7.6. It uses the car's dashcam.
It is called **Camera** on the car. Package: `com.gil.byd.destroyer.camera`. **Private: it contains Google's code, so keep this repository and its APKs private.**

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/darkfakinaway69)

![Screens](docs/screens.png)

- Photo, Night shot, Video and Time Lapse (5× to 120×)
- Better light and colour (HDR), combined photos for less grain, or fast photos
- Zoom up to 8×, screen light and mirror for selfies
- Pixel-style buttons sized for a car, for left- or right-hand drive
- Covers BYD's arrow tab on the screen edge; the reversing camera always comes first

## Install

Get `BYD-Destroyer-Camera.apk` from **Releases**. It installs beside the old "BYD Camera" (`com.google.android.GoogleCamera`): uninstall that one.

## Build

`bash build.sh pixel-camera.apk`, with Pixel Camera **7.6.008.327100377** (63382220, arm64-v8a, Android 11+) from APKMirror.

## Test

- Car: `test/byd-camera.sh` in ATVTools, option 6.
- Emulator: `test/START-AUTO-TEST.bat`.
