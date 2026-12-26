# Netikash Live: Live-Stream Shopping App

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

A Flutter mobile app for live-stream shopping. Sellers go live and show products, viewers watch the stream, browse the catalog and check out in the same app. Live video uses [VideoSDK](https://www.videosdk.live/) with HLS for viewers. Firebase is set up as the backend.

## Features

- **Live streaming:** create or join a room, host controls (mic, camera, start HLS), speaker and viewer views, HLS playback for viewers
- **Shopping:** home feed, categories, product pages, seller profiles, cart, payment and confirmation
- **Orders:** order history, order details, cancellations, reviews
- **Account:** splash screen, sign up and sign in with OTP entry, profile, settings, activity feed

## Tech stack

| Area | Packages |
|---|---|
| Live video | `videosdk`, `flutter_vlc_player` |
| Backend | `firebase_core` (initialized), with `firebase_auth`, `cloud_firestore` and `firebase_storage` added as dependencies |
| Other | `http`, `shared_preferences`, `animated_splash_screen` |

## Running locally

Requirements: Flutter SDK (Dart `>=2.19.3 <3.0.0`), a Firebase project, and a VideoSDK account.

```bash
flutter pub get
flutter run
```

Configuration:
1. **Firebase:** replace `android/app/google-services.json` and `lib/firebase_options.dart` with your own project's config. The FlutterFire CLI (`flutterfire configure`) generates both.
2. **VideoSDK:** generate a token in the VideoSDK dashboard and set it in `lib/pages/api_call.dart`.

## Status

The front end is complete and live streaming works through VideoSDK. The shopping, auth and order screens are UI only and not yet connected to Firebase.

## Project structure

```
lib/
├── main.dart              # app entry, Firebase init
├── pages/                 # full screens: auth, home, product, cart, payment, orders, live stream
├── screens/               # reusable sections: category grids, product cards, side bar, drawers
└── participant_tile.dart  # live-stream participant video tile
```
