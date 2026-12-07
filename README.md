# Eye Detect AI

Android client for a diabetic-retinopathy (DR) screening pipeline, written in Kotlin
with Jetpack Compose and CameraX.

The app captures a fundus photograph on the phone, gates it on image quality before
anything leaves the device, sends it to the inference backend, and shows a traffic-light
screening result with a confidence score and a Grad-CAM heatmap of the region the model
reacted to. Results are kept in an encrypted local history, and a separate eye-care
module runs guided exercises with reminders.

> **Not a medical device.** This is a research prototype built for a screening study.
> It is not validated for clinical use and must not be used to diagnose or rule out
> disease. Every result is subject to review by an ophthalmologist.

O'zbekcha hujjat: [README.uz.md](README.uz.md)

## Screening flow

1. **Patient** — patient identifier and which eye is being imaged.
2. **Camera** — CameraX capture with a gallery fallback. Before upload, on-device
   analyzers check that the frame is usable: `FrameQualityAnalyzer` (sharpness and
   exposure), `EyeDetectionAnalyzer` (ML Kit face detection), `EyeSymmetryAnalyzer`
   and `PupilHeuristics`.
3. **Result** — traffic light (🔴 refer / 🟢 no refer / ⚪ ungradable), confidence
   percentage, and the Grad-CAM heatmap returned by the backend.
4. **History** — every screening is stored locally and can be reviewed later.

The image is uploaded as multipart to `POST /predict` with upload progress reporting
(`ProgressRequestBody`); the response contract lives in `PredictResponse.kt`.

## Features

- **On-device quality gating** so unusable frames are rejected before they cost a round
  trip, which matters on the unreliable connections this is meant to run on.
- **Encrypted screening history** — Room with SQLCipher, the passphrase handled by
  `DatabaseKeyProvider` rather than hardcoded.
- **Eye-care exercise module** — blink-and-palm, focus shift and follow-the-dot
  exercises, with WorkManager-scheduled reminders and notifications.
- **Multi-language UI** — locale stored in DataStore (`LocalePrefs`) and switchable
  in-app (`LanguagePicker`).
- **Release-time secret checks** — the `checkReleaseSecrets` Gradle task fails the
  release build unless `RELEASE_API_URL` is an HTTPS URL and `API_KEY` is no longer the
  placeholder, so a debug backend or a committed placeholder key cannot ship.
- **Tested** — JUnit, Robolectric, coroutines-test and MockWebServer for unit tests;
  Espresso and Compose UI tests for the screening flow and result screen.

## Project structure

```
app/src/main/java/com/eyedetect/ai/
├── MainActivity.kt            navigation across screens
├── EyeCareApp.kt              application entry point
├── ScreeningViewModel.kt      upload logic + UI state
├── LocalePrefs.kt             language preference
├── data/
│   ├── ApiService.kt          Retrofit endpoint (POST /predict)
│   ├── ApiClient.kt           Retrofit/OkHttp setup
│   ├── PredictResponse.kt     API response model
│   ├── ProgressRequestBody.kt upload progress
│   ├── eyecare/               exercise models + preferences
│   └── history/               Room + SQLCipher screening history
├── eyecare/                   exercise view models, reminders, notifications
├── ui/                        Compose screens, components, theme
└── vision/                    frame quality, eye detection, symmetry, pupil heuristics
```

Unit tests live in `app/src/test`, instrumented tests in `app/src/androidTest`.

## Getting started

Open the repository root in Android Studio (Giraffe or newer). `minSdk` is 24,
`compileSdk` and `targetSdk` are 34. To build from the command line, use the included
Gradle wrapper.

Debug builds default to `http://10.0.2.2:8000/`:

| Setup | Base URL |
| --- | --- |
| Emulator, backend on host | `http://10.0.2.2:8000/` |
| Physical device, same Wi-Fi | `http://<LAN-IP-OF-YOUR-MACHINE>:8000/` |
| ngrok tunnel | `https://xxxx.ngrok-free.app/` |

The trailing `/` is required. For release builds, set both values in
`local.properties` (never committed):

```properties
RELEASE_API_URL=https://api.your-backend.example.com/
API_KEY=your-real-key
```

Run on a physical device — emulator camera support is limited, so use the gallery
fallback there.

```bash
./gradlew test                    # unit tests
./gradlew connectedAndroidTest    # instrumented tests, needs a device
./gradlew assembleDebug
```

## Dependencies

Jetpack Compose (Material 3), CameraX, ML Kit face detection, Retrofit + OkHttp,
Coil, Room + SQLCipher, DataStore, WorkManager. Full list in `app/build.gradle.kts`.

## Roadmap

- Preview and confirm step before the image is sent
- Broader handling of failed and partial uploads
- Quality tuning for real fundus lens adapters
- Offline capture queue so screenings survive a dead connection

## Contributing

Issues and pull requests are welcome. For behavioural changes, please open an issue
first so the approach can be agreed before the code is written.

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
