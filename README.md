# MediaVerse

An offline-first video and music player for Android. MediaVerse scans your local media library, keeps playback alive in the background, and remembers your queue after a restart.

## Features

- **Offline-first** — plays video and music from local storage, no network required.
- **Library scanning** — discovers media on the device and organizes it for browsing.
- **Background playback** — keeps playing when the app is in the background or the screen is off.
- **Persistent queue** — restores your playback queue and position after a restart.
- **Play Store release** — shipped and available on Google Play.

## Tech stack

- **Kotlin** — primary language.
- **Media3 (ExoPlayer)** — media playback, background service, and notification controls.
- **Offline storage** — local database for library metadata and queue state.

## Getting started

### Prerequisites

- Android Studio (latest stable)
- JDK 17+
- Android SDK (minSdk/targetSdk as configured in `build.gradle`)

### Build

```bash
git clone https://github.com/deepak0362002-svg/mediaverse-app.git
cd mediaverse-app
./gradlew assembleDebug
```

### Run

Open the project in Android Studio and run on an emulator or a physical device with local media files.

## Project structure

```
mediaverse-app/
├── app/
│   ├── src/main/java/...   # Kotlin sources
│   ├── src/main/res/        # Layouts, drawables, strings
│   └── build.gradle.kts
├── gradle/
└── README.md
```

## Author

**Deepak** — Android Developer & Algo Trading Bot Builder

- Email: deepak0362002@gmail.com
- GitHub: [deepak0362002-svg](https://github.com/deepak0362002-svg)

## License

All rights reserved. Contact the author for licensing inquiries.
