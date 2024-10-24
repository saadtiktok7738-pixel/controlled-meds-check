# controlled-meds-check

![arm64](https://img.shields.io/badge/ABI-arm64--v8a-lightgrey) ![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![MIT](https://img.shields.io/badge/license-MIT-green)

## What's new

**0.1.0** — first cut

- Readable risk rules in plain Kotlin
- State machine: idle, need face, checking, cleared, blocked
- A match for someone else is a block
- Works with any sign-in you already have

**Unreleased** — planned

- Load rules from a JSON file so they can change without a release
- Add a velocity rule (too many events per hour)
- Log rule hits for tuning
- Unit tests for each rule

## About

Asks a customer for a face check only when a risk rule fires, so most sessions are never interrupted. Counter staff confirm the person collecting a controlled prescription matches the one on file.

Built on the on-device FaceOnLive SDK ([Android SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)). Nothing is uploaded for the check itself.

## Getting started

- **SDK:** Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`.
- **Licence:** You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
- **Build:** Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24.
- **Device:** Deploy to a phone, not an emulator.
- **Try it:** Press the two buttons: a small action clears at once, the big one from a new device asks for a face check.

## Links

For the server-side version of this whole flow, see https://github.com/faceonlive/idv-agent.
