<div align="center">

<img src="assets/branding/app-icon.png" alt="Whistle Panic! app icon" width="110" />

# Whistle Panic!

**A fast kitchen timing game: up to four pressure cookers build steam, and you tap each one at the right whistle before a lid blows.**

**Coming soon**

**Android · iOS**<br/>
Flutter · Flame · Dart · Firebase

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?logo=apple&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![Coming soon](https://img.shields.io/badge/Coming%20soon-555555)

<table>
  <tr>
    <td><img src="assets/screenshots/whistle-panic-home.webp" width="250" alt="Whistle Panic home screen" /></td>
    <td><img src="assets/screenshots/whistle-panic-kitchen.webp" width="250" alt="Kitchen screen with cooker skins unlocked by Chef Rank" /></td>
  </tr>
</table>
<sub>Screens rendered from the app's UI tests with sample data.</sub>

</div>

---

## Coming soon

Whistle Panic! is coming soon. There is no store listing to link yet.

## Product at a Glance

|  |  |
|---|---|
| **What it is** | A casual timing game set in a busy kitchen |
| **Platforms** | Android and iOS (Flutter) |
| **Content** | A 1,000-level campaign, an endless mode, daily orders and 50 Chef Ranks |
| **Rules** | Tap in the green zone to serve; three blown lids end the shift |
| **Accessibility** | Screen-reader cooker readings and a reduced-motion option |
| **Languages** | 15 interface languages |
| **Code size** | About 35k lines of Dart, with 148 test files |


## Screenshots

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/whistle-panic-home.webp" width="220" alt="Whistle Panic home screen"/><br/><sub><b>Home</b><br/>Modes and daily orders</sub></td>
    <td align="center"><img src="assets/screenshots/whistle-panic-kitchen.webp" width="220" alt="Kitchen screen with cooker skins unlocked by Chef Rank"/><br/><sub><b>Kitchen</b><br/>Cooker skins by Chef Rank</sub></td>
    <td align="center"><img src="assets/screenshots/whistle-panic-result.webp" width="220" alt="Level result screen with three stars"/><br/><sub><b>Result</b><br/>Three-star ratings</sub></td>
    <td align="center"><img src="assets/screenshots/whistle-panic-level-map.webp" width="220" alt="Level map with stars per level"/><br/><sub><b>Level map</b><br/>Campaign progress</sub></td>
  </tr>
</table>

## Key Features

- **Timing play.** Up to four cookers, each on its own schedule.
- **Campaign and endless.** Star ratings per level and a score-chasing mode.
- **Combos and rush hours.** Golden dishes and streaks reward good timing.
- **Chef Ranks.** Unlock cooker skins and kitchen themes.
- **Offline first.** Play without a network, with optional sign-in backup.

## Engineering Highlights

### Visual regression with golden tests
- **Problem:** a game UI breaks visually long before it breaks logically.
- **Approach:** key screens and states are rendered in tests and compared with stored images.
- **Outcome:** layout regressions are caught without a device.

### A tutorial that slows the game
- **Problem:** a timing game is hard to learn at full speed.
- **Approach:** a coach walks through the first actions with the board slowed down.
- **Outcome:** new players learn the green zone before the pressure rises.

### Playable without sight of the gauge
- **Problem:** the whole mechanic is a visual gauge.
- **Approach:** cooker states are exposed to screen readers, and motion can be reduced.
- **Outcome:** more people can play.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Whistle Panic! system overview diagram" width="900" />
</p>

```mermaid
flowchart LR
    C[Cooker builds steam] --> T{Tap timing}
    T -->|green zone| S[Dish served]
    T -->|too late| B[Lid blows]
    S --> P[Score, combo, rank]
    B --> L[Three ends the shift]
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| Game | Flutter, Flame, `flame_audio` |
| State | `flutter_riverpod` |
| Firebase | Auth, Remote Config, Messaging, analytics, crash reporting |
| Monetisation | Ads with a remove-ads purchase |
| Testing | Unit, widget and golden tests |


## Documentation

| Read | For |
|---|---|
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | End-to-end write-up |
| [Architecture](docs/ARCHITECTURE.md) | Layers, flows and diagrams |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Product overview](docs/PRODUCT_OVERVIEW.md) | Features and flows |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |


## Source Code

This repository is a portfolio showcase for an application that is coming soon. Production source code is maintained privately. See [RIGHTS.md](RIGHTS.md) for usage terms.
