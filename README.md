## Agora GetX App

This Flutter app includes:
- GetX routing and controllers
- Mock auth via ReqRes
- Users list with offline cache
- One-to-one video call via `agora_rtc_engine`
- Permissions and native splash

### Setup
1) Set your Agora App ID in `lib/app/modules/call/controllers/call_controller.dart`:
```
static const String appId = 'YOUR_AGORA_APP_ID';
```
Optionally set a temp `token` if required.

2) Install deps and create splash:
```
flutter pub get
dart run flutter_native_splash:create
```

3) iOS: open `ios/Runner.xcworkspace`, set Team. Android: debug works out of the box.

### Run
```
flutter run
```

### Test Login
Use ReqRes credentials, e.g. email `eve.holt@reqres.in`, password `pistol`.

### Notes
- Screen share: Android demo toggle via `startScreenCapture/stopScreenCapture`. iOS requires Broadcast Upload Extension; omitted in this demo.
- Replace app icons if desired and reconfigure.

### Build
- Android Debug: `flutter build apk`
- iOS Debug: open in Xcode, set signing team, run.

### Permissions
- Android: `INTERNET`, `CAMERA`, `RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS`.
- iOS: `NSCameraUsageDescription`, `NSMicrophoneUsageDescription`.

# agora_getx_app

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
