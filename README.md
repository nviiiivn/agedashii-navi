# Agedashii Navi (xnav.k)

A motorcycle navigation and ride-telemetry app for Android and iPhone/iPad, written in Kotlin. It is the native rewrite of xNav, the navigation page of the [Agedashii](https://github.com/nviiiivn/agedashii) dashboard.

It is built for one rider and two bikes (a 1993 Honda Nighthawk CB750 and a Ninja EX250), and it is meant to keep working with no signal.

| Ride | Menu | Look and bike |
|---|---|---|
| ![The map while riding](docs/screens/ride-map.png) | ![The menu](docs/screens/menu.png) | ![Themes and bike choice](docs/screens/look-and-bike.png) |

| Voice lines | Gauges and sensors | Ride channels |
|---|---|---|
| ![Recordable voice lines](docs/screens/voice-lines.png) | ![Gauge layouts and sensors](docs/screens/gauges-and-sensors.png) | ![Channels a ride records](docs/screens/ride-channels.png) |

## What it does

- **Offline map and routing.** Vector map tiles and the route graph live on the phone. "Around" (what is nearby, by category) is the one page that needs signal.
- **Turn-by-turn voice, in your own voice.** Every line (turns, distances, off route, rerouting, speeding) can be replaced with your own recording; the built-in lines ship with the app.
- **Gauges over the map.** Six layouts (Ribbon, Corners, Gunsight, Column, Strip, Minimal). Only the sensors behind the gauges on screen are switched on.
- **Ride recording.** A ride log holds what the phone measured (position, speed, heading, altitude, acceleration, rotation, pressure, compass, battery, loudness) and what is computed from it (braking and drive g, cornering load, lean, grade, climb rate, distance).
- **RPM from the exhaust note.** With the microphone turned on, the app estimates engine speed from the sound of the bike. It is off unless you turn it on.
- **Themes for riding.** Night, Day, Sunlight, Red night and others, with an option to follow the sun.

## What is in this repository

| Folder | What it holds |
|---|---|
| `core/` | Shared Kotlin with no Android in it: geometry, guidance, gears, RPM, telemetry, daylight, places. Ported from the original Python and checked against it by golden tests. |
| `app/` | The Android app (Jetpack Compose). |
| `ios/`, `iosApp/` | The iPhone and iPad build. GitHub Actions builds an unsigned IPA on every push to the `ios` branch. |
| `mapdata/` | Tools that build the vector tiles and the per-theme map styles. |
| `tools/` | Scripts that produce the golden files the core's tests compare against. |
| `KNOWN.md` | What is true of the app today and not yet fixed. |

## Build

Android, from the repository root:

```
./gradlew :core:test
./gradlew :app:assembleDebug
```

The iPhone build runs in GitHub Actions (`.github/workflows/ios.yml`); `iosApp/README.md` has the details.

## State

Version 0.9.0. It runs on the author's phone and in emulators. `KNOWN.md` lists what has only been checked in an emulator and what has not been checked on a real ride.
