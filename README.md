# NDI Tools: Android NDI Video Monitor

**Kotlin, Jetpack Compose, C++ (JNI/NDK), NDI SDK**

An Android app that discovers NDI video sources on the local network and displays them live, turning a phone or tablet into a wireless studio monitor.

## Features

- **Automatic discovery:** finds NDI sources on the same network and groups them by device.
- **Live video:** receives and renders the selected source in real time.
- **Stable source list:** a 3-second grace period keeps sources from flickering when a scan briefly misses them.
- **Disconnect handling:** returns to scanning when the connected source disappears.
- **Bandwidth selection:** 360p uses NDI's low-bandwidth stream; 720p and 1080p use the full-bandwidth stream.
- **Touch controls:** pinch to zoom up to 5x, drag to pan, and auto-hiding controls.
- **Light and dark themes**, with the choice saved between sessions.

## How It Works

```mermaid
flowchart LR
    A[NDI sources on LAN] --> B[Discovery and source cache<br/>C++]
    B -->|JNI| C[NDIManager<br/>Kotlin]
    C --> D[Compose UI]
    D -->|selected source and Surface| E[Receiver thread<br/>C++]
    A -->|video frames| E
    E -->|RGBA pixels| F[SurfaceView]
```

1. The app acquires a Wi-Fi multicast lock so that Android can receive discovery traffic.
2. A persistent native NDI finder is polled every 200 ms while the monitor screen is open, and results go through a timestamped cache.
3. When a source is selected, a C++ thread captures its frames, converts them to RGBA (BGRA/BGRX, RGBA/RGBX, UYVY and NV12 inputs are handled), and writes them directly to an `ANativeWindow`.

## Tech Stack

| Area | Technology |
| --- | --- |
| UI | Jetpack Compose, Material 3 |
| App logic | Kotlin 2.0, Coroutines |
| Native layer | C++, JNI, Android NDK, CMake |
| Video | NDI SDK, `ANativeWindow` |
| Platform | Android 12+ (min SDK 31, target SDK 34) |

## Project Structure

```
app/src/main/
├── cpp/native-lib.cpp       # NDI discovery, receiving, and rendering
├── java/com/example/myapplication/
│   ├── HomeActivity.kt      # Launcher activity
│   ├── Home.kt              # Home screen UI
│   ├── MainActivity.kt      # NDIManager, app lifecycle, JNI bindings
│   ├── NDIScreen.kt         # Monitor screen, settings, source picker
│   └── theme.kt             # Theme preference storage
└── jniLibs/                 # NDI libraries and headers
```

## Getting Started

**Requirements:** Android Studio with JDK 17 or later, the Android NDK, CMake 3.10.2, and a device running Android 12 or later.

1. Clone the repository:
   ```bash
   git clone https://github.com/pejuangvscode/ndi-monitor.git
   ```
2. Open it in Android Studio and let Gradle sync.
3. Run the app on a device connected to the same network as an NDI source, such as NDI Test Patterns or OBS Studio with an NDI plugin.
4. Tap **Studio Monitor**, open the menu, then choose a device and source.

## Current Limitations

- Video only; audio frames are received but not played.
- 720p and 1080p request the same full-bandwidth stream, so the actual resolution depends on the source.

## Acknowledgements

NDI® is a registered trademark of Vizrt NDI AB. This is an independent project and is not affiliated with or endorsed by Vizrt. Third-party licenses for the bundled NDI libraries are included in `app/src/main/jniLibs/`.
