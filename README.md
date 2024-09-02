# Offline queue and sync for the HR desk

Works with no signal at the HR desk and syncs decision results to your server whenever a connection appears.

Early and small. The flow works end to end in the sample, but expect rough edges.

## Recipes

### 1. Run it

- **SDK:** Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`.
- **Licence:** Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
- **Build:** Android Studio Hedgehog or newer with JDK 17. Open the project and wait for the sync.
- **Device:** Plug in an arm64 phone and run the `app` configuration.
- **Try it:** Identify a photo with airplane mode on, then turn it off and watch the queue drain.

### 2. Change the threshold

Edit `Policy.kt`. The match limit is 0.80 and liveness is 0.55. Move them in small steps and re-test with the same photos each time.

### 3. Adapt it to your own hire flow

HR matches a new starter to the photo they supplied during onboarding. Change the strings and the decision callback; the engine calls stay the same. Passport and ID photos are often years old. Expect a lower score than a fresh selfie and review borderline cases by eye.

### 4. Hook it up to something

The decision comes back as plain Kotlin, so wiring it to a door, a server or another screen is a few lines. For a complete verification service with documents, see https://github.com/faceonlive/idv-agent.

## Credit

Face matching and liveness come from the FaceOnLive Android SDK, so the images never leave the phone: [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).
