# Farm labour attendance (guided enrolment)

![arm64](https://img.shields.io/badge/ABI-arm64--v8a-lightgrey) ![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![MIT](https://img.shields.io/badge/license-MIT-green)

## Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Policy reference](#policy-reference)
- [Build and run](#build-and-run)
- [See also](#see-also)

## Overview

A guided capture screen that coaches the worker into a good enrolment photo before saving them.

`EnrolActivity` extends the SDK's `FaceCaptureActivity`, which shows an oval overlay, coaches the person and auto-captures when the face is acceptable. The result panel asks for a name and a gang no., then `FaceGallery.enroll` applies the quality and duplicate checks.

## Architecture

```
  FaceCaptureActivity (oval + coaching) --> your review panel --> FaceGallery.enroll
                                                                   |
                                              quality + duplicate checks --> saved / rejected
```

Files:

- `App.kt`
- `EnrolActivity.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Policy.kt`
- `Ui.kt`
- `res/layout/panel_enrol.xml`

## Policy reference

| Setting | Value | What it does |
|---|---|---|
| `Policy.MATCH` | 0.78 | similarity needed to count as the same worker |
| `Policy.LIVENESS` | 0.50 | liveness score needed before a match is even tried |
| `Policy.COOLDOWN_SEC` | 6 | seconds before the same worker can trigger again |
| `Policy.MAX_FAILS` | 4 | failed tries before it hands over to a person |

## Build and run

`app/libs/` needs the FaceOnLive aar (plus the capture module for the guided screen); it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android. You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`. Android Studio Hedgehog or newer with JDK 17. Open the project and wait for the sync. Deploy to a phone, not an emulator. Tap *Start enrolment*, follow the oval, then fill in the name and the gang no. on the review panel.

## See also

- The biometric part is the FaceOnLive on-device SDK (https://github.com/FaceOnLive/Face-Recognition-SDK-Android); this repo is the app around it.
- This app only does the face. For a full ID verification flow, take a look at https://github.com/faceonlive/idv-agent.
