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
- **[openWakeWord maker](https://github.com/darkfakinaway69/openwakeword-maker)** — Generates custom on-device .tflite wake word models for BYD Destroyer Assistant on GitHub Actions.

---

# BYD Destroyer Camera

A camera app for BYD head units (DiLink 3.0, Android 10), based on Google Pixel Camera 7.6. It uses the car's dashcam and appears as **Camera** on the head unit.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/darkfakinaway69)

![Screens](docs/screens.png)

## Features
- **Photo, Night shot, Video, and Time Lapse** (5× to 120×)
- **Better light and color (HDR)**, combined photos for less grain, or fast single-shot photos
- **Zoom up to 8×** with optional quick zoom buttons and pinch-to-zoom
- **Selfie tools:** screen light (warm / soft white / cool white) and mirror saved photos
- **Built-in photo & video viewer:** swipe, grid view, pinch zoom, video playback, and delete
- **Optional date stamp** on photos and Night shots
- **22 color palettes** and Auto / Light / Dark / AMOLED themes for Settings
- **Car-friendly layout** for left- or right-hand drive (large touch targets)
- **Covers BYD's screen-edge arrow tab** while keeping the reversing camera unobstructed
- **Voice control support** with [BYD Destroyer Assistant](https://github.com/darkfakinaway69/BYD-Destroyer-Assistant) (photo, Night photo, video, time lapse)

## Install
1. Download `BYD-Destroyer-Camera.apk` from [**Releases**](https://github.com/darkfakinaway69/BYD-Destroyer-Camera/releases/latest).
2. Install it on your BYD head unit (if you have an older BYD Camera build installed, uninstall that one first).
3. Allow the camera and storage permissions when asked. If you want BYD's edge arrow tab covered, allow **Display over other apps** when prompted.

## Notes
- Android 10+ (arm64-v8a). Tested on a BYD Destroyer 05 (DiLink 3.0, 1920×1080 at 240 dpi).
- The reversing camera always takes priority and is never covered.
- Not affiliated with Google. "Pixel" is a trademark of Google LLC.
