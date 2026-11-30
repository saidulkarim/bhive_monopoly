# 🎲 bHiVE Monopoly

**A bilingual strategic property-trading board game for Android and Web, built with Flutter.**

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Web](https://img.shields.io/badge/Platform-Web-blue)
![Status](https://img.shields.io/badge/Status-Beta-orange)

bHiVE Monopoly brings property-trading strategy to an English and Bangla gaming experience. Buy properties, collect rent, negotiate trades, and manage your money through a responsive interface with computer opponents and local multiplayer options.

**বাংলায় খেলুন:** বাংলা গেম বোর্ড ও পরিচিত বাংলাদেশি স্থানের নামের সঙ্গে উপভোগ করুন সম্পত্তি কেনাবেচা ও কৌশলের খেলা।

> **Beta notice:** This project is in early testing. Gameplay, interface details, and available features may change before the stable release. Please report bugs and suggestions through this repository's Issues tab.

## Download and Install

**[⬇ Download Android APK — v1.0.0-beta.1](https://github.com/saidulkarim/bhive_monopoly/releases/download/v1.0.0-beta.1/bhive-monopoly-v1.0.0-beta.1-android.apk)**

[Beta release notes](https://github.com/saidulkarim/bhive_monopoly/releases/tag/v1.0.0-beta.1) · [All releases](https://github.com/saidulkarim/bhive_monopoly/releases)

1. Click **Download Android APK** above to download the beta build directly.
2. Open the downloaded APK on your Android device.
3. If prompted, allow installation from the browser or file manager used to open the APK.
4. Complete installation and launch **bHiVE Monopoly**.

The automatically generated **Source code (zip)** and **Source code (tar.gz)** downloads contain project source files. Download the **APK** to install the Android game.

**Web:** The project also targets web browsers. To run the web version locally, see [Run from Source](#run-from-source).

## Screenshots

<table>
  <tr>
    <th>Start Monopoly Game</th>
    <th>Game Mode Selection</th>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/saidulkarim/certificates/main/bhive_monopoly/1.jpeg" alt="bHiVE Monopoly start screen" width="320"></td>
    <td><img src="https://raw.githubusercontent.com/saidulkarim/certificates/main/bhive_monopoly/2.jpeg" alt="bHiVE Monopoly game mode selection" width="320"></td>
  </tr>
  <tr>
    <th>Main Game Board</th>
    <th>Main Game Board — Bangla</th>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/saidulkarim/certificates/main/bhive_monopoly/3.jpeg" alt="bHiVE Monopoly main game board in English" width="320"></td>
    <td><img src="https://raw.githubusercontent.com/saidulkarim/certificates/main/bhive_monopoly/4.jpeg" alt="bHiVE Monopoly main game board in Bangla" width="320"></td>
  </tr>
</table>

## Game Features

### Property Trading and Strategy

- 40-space board with properties, railway stations, utilities, and special spaces.
- Property purchasing, rent collection, auctions, and trading.
- House and hotel construction, mortgages, and debt management.

### Game Modes and Computer Opponents

- Local pass-and-play multiplayer.
- LAN multiplayer.
- Offline computer opponents with four difficulty levels: **Easy, Normal, Hard, and Expert**.
- AI decisions covering investment risk, competitive bidding, trade evaluation, and cash management without external AI services.

### English and Bangla Experience

- International property names on the English board and recognizable Bangladeshi locations on the Bangla board.
- Localized typography, numerals, and configurable currency display.
- Localized game activity with category icons, player filters, and financial indicators.

### Board Views and Game Progress

- 2D and 3D board views.
- Animated dice, smooth token movement, manual zoom, and camera controls.
- Saved-game restoration, match history, and customizable preferences.
- Responsive dark-and-gold interface for phones, tablets, and web browsers.

## Getting Started with a Game

1. Launch **bHiVE Monopoly** and start a new game.
2. Choose a game mode and configure the available player settings.
3. Choose your preferred language through the available language settings.
4. Begin playing, take turns, and manage your properties and cash.

## Run from Source

### Requirements

- Flutter SDK with a Dart SDK compatible with `pubspec.yaml`.
- Android SDK and an Android device or emulator for Android development.
- Chrome for web development.
- An editor such as Visual Studio Code or Android Studio.

Open a terminal in the project folder containing `pubspec.yaml`.

### Check the Environment and Install Dependencies

```bash
flutter doctor
flutter pub get
```

### Run on Android

Connect an Android device with USB debugging enabled, or start an Android emulator. Find its device ID and run:

```bash
flutter devices
flutter run -d <android-device-id>
```

Replace `<android-device-id>` with the ID shown by `flutter devices`.

### Run in Chrome

```bash
flutter run -d chrome
```

### Analyze and Test

```bash
flutter analyze
flutter test
```

### Build for Distribution

For an Android release APK, configure release signing first, then run:

```bash
flutter build apk --release
```

APK output:

```text
build/app/outputs/flutter-apk/app-release.apk
```

For a web release build:

```bash
flutter build web --release
```

Web output is generated in `build/web/`.

## Beta Testing and Feedback

Please test a complete game session as well as individual actions. Feedback is especially useful for:

- Turn progression, property transactions, rent, auctions, and financial calculations.
- Computer opponent behaviour at each difficulty level.
- Local and LAN multiplayer behaviour on your devices.
- English and Bangla text, numerals, and layout.
- Saved-game restoration and app reopening.
- Performance, animations, and layout across screen sizes.

### Report a Bug

Open an issue in this repository and include:

```text
App version or release tag:
Platform (Android / Web):
Device model and Android version, or browser and version:
Game mode and language:
Steps to reproduce:
Expected behaviour:
Actual behaviour:
Screenshot or screen recording, if available:
```

For feature requests, describe the proposed behaviour and how it would improve the game.

## Development Tools and Technologies

| Category | Technology |
| --- | --- |
| Framework and language | Flutter, Dart |
| State management | Riverpod |
| Localization | Flutter Localization, intl |
| Local storage | SharedPreferences, Path Provider |
| Multiplayer communication | WebSocket |
| 3D model rendering | Model Viewer Plus |
| Testing | Flutter Test |
| Development environment | Visual Studio Code, Android SDK, Chrome |
| Version control | Git, GitHub |
| Target platforms | Android, Web |

## Major Development Activities

- Cross-platform game development for Android and Web.
- Game engine, financial rules, and property management.
- Offline AI and local multiplayer gameplay.
- Responsive board design, animations, and rendering optimization.
- Bilingual localization and structured game activity tracking.
- Game persistence, automated testing, and regression testing.

## Developer and Credits

**Design and Development:** bHiVE  
**Mobile:** [+8801312663311](tel:+8801312663311)  
**Email:** [saidul.cse.ju@gmail.com](mailto:saidul.cse.ju@gmail.com)  
**Website:** [imrony.dev](https://imrony.dev)

## Copyright

Copyright © 2026 bHiVE. All rights reserved.

bHiVE Monopoly is an independently developed game.
