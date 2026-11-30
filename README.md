English | [Italiano](README.it.md)

# EcoTrack – Android

EcoTrack Android app: helps users find waste bins around them.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-34A853?logo=android&logoColor=white)
![Google Maps](https://img.shields.io/badge/Google%20Maps-4285F4?logo=googlemaps&logoColor=white)
![Retrofit](https://img.shields.io/badge/Retrofit-48B983)
![MVVM](https://img.shields.io/badge/MVVM-555555)

**Authors:** Eglantin Jani ([@eglantinjani](https://github.com/eglantinjani)), Salvatore Gesualdo ([@salvatoregesualdo](https://github.com/salvatoregesualdo)), Gledjan Meta ([@GledianMeta](https://github.com/GledianMeta)), Pietro Pappalepore ([@Darkheart298](https://github.com/Darkheart298))

**Period:** November 2024 – January 2025

## Context

Web and Android app developed with my team for the **Software Architecture and Pattern Design** course. EcoTrack has a web app for waste collectors and an Android app for users.

## Features

- Map of bins around you, with type and filling level
- Walking route to the bin
- Report a problem with a bin
- Waste collection calendar
- Unit and instrumented tests

## Installation

Requirements: Android Studio and the running [EcoTrack backend](https://github.com/ecotrack-project/ecotrack-backend).

```bash
git clone https://github.com/ecotrack-project/ecotrack-android.git
```

Open the project in Android Studio and fill in your Google Maps API key in `app/src/main/res/values/strings.xml`.

## Usage

Run the app on an emulator or a phone. On the emulator the backend is reached at `http://10.0.2.2:8080`.

## Versions

| Branch | Content |
|---|---|
| [`main`](../../tree/main) | Final version |
| [`exam`](../../tree/exam) | Version presented at the exam |

## Structure

```
ecotrack-android/
└── app/src/
    ├── main/java/com/ecotrack/android/
    │   ├── ui/                          # home, map and report
    │   └── services/                    # backend calls
    ├── test/                            # unit tests
    └── androidTest/                     # instrumented tests
```

## License

MIT
