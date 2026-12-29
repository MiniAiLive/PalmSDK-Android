# MiniAiLive Palm SDK for Android

On-device palm recognition (detection, verification, liveness) for Android.
Everything runs **locally on the device** — palm images are never uploaded, and
only an opaque encrypted template is stored.

**Version:** 3.0.0
**Package:** `ai.tensormedical.palmid.sdk`
**Delivery:** `palmid-sdk-release.aar` (ships with the models and native runtime bundled in)

## Quick start

- [ ] Download the [Latest Full Code SDK (recommended)](https://drive.google.com/file/d/1ots3DOmypZFWfG8YsHPnZDHBgeQ0KwzI/view?usp=drive_link).
- [ ] Download the [Latest APK demo](https://drive.google.com/file/d/1F-RXpVtvs06suQ928MLl8su9ENx0fT0K/view?usp=sharing).

---

## 1. Requirements

| Item | Requirement |
|------|-------------|
| Min Android | API 24 (Android 7.0) |
| ABIs | `arm64-v8a`, `armeabi-v7a` (real devices; the camera is required) |
| Permission | `android.permission.CAMERA` |
| Extra dependencies | **None** — the AAR already bundles the inference runtime and the encrypted models |

The SDK is licensed **per Android application**. One license works only for the
exact `applicationId` it was issued for.

---

## 2. Request your license

Please change default **`applicationId` demo.miniailive.palm** with your own application Id.
**send us your `applicationId`, and we send back your license string.**

### 2.1 Find your applicationId

It's in your app module's `build.gradle` / `build.gradle.kts`:

```kotlin
android {
    defaultConfig {
        applicationId = "com.yourcompany.yourapp"   // <-- this value
    }
}
```

### 2.2 Send it to MiniAiLive

Email your `applicationId` to MiniAiLive at the address we provided
(e.g. `info@miniai.live`). A short message is all we need:

```
To: info@miniai.live
Subject: Palm SDK license request

Company:        <your company>
applicationId:  your own application ID
Platform:       Android
```

We'll reply with a **license string** (a single line of text) for that
`applicationId`.

---

## 3. Add the SDK to your app

1. Copy `palmid-sdk-release.aar` into your app module's `libs/` folder:
   ```
   app/libs/palmid-sdk-release.aar
   ```
2. Add it as a dependency in `app/build.gradle.kts`:
   ```kotlin
   dependencies {
       implementation(files("libs/palmid-sdk-release.aar"))
   }
   ```
3. Make sure your packaging keeps native libraries page-aligned (default on
   modern AGP, shown here explicitly):
   ```kotlin
   android {
       packaging { jniLibs { useLegacyPackaging = false } }
   }
   ```
4. Declare the camera in `AndroidManifest.xml`:
   ```xml
   <uses-permission android:name="android.permission.CAMERA" />
   <uses-feature android:name="android.hardware.camera.any" android:required="true" />
   ```

---

## 4. Add your license

The license string is passed to `PalmEngine.init(...)`. Keep it out of source
control by putting it in a `BuildConfig` field:

```kotlin
// app/build.gradle.kts
android {
    defaultConfig {
        buildConfigField("String", "PALM_LICENSE", "\"PASTE_YOUR_LICENSE_STRING_HERE\"")
    }
    buildFeatures { buildConfig = true }
}
```

Paste the single-line license string we sent you between the `\"...\"`. It must
be on one line with no spaces or line breaks.

---

## 5. Initialize

Call `init` once (e.g. in your `Application` or before the first scan). It
verifies the license and loads the engine; it returns a `Status`.

```kotlin
import ai.tensormedical.palmid.sdk.PalmEngine

when (val status = PalmEngine.init(context, BuildConfig.PALM_LICENSE)) {
    PalmEngine.Status.OK -> {
        // ready to enroll / match
    }
    else -> {
        // see the Status table below
        Log.e("Palm", "init failed: $status")
    }
}
```

You can read the SDK version at runtime via `PalmEngine.VERSION` and
`PalmEngine.VENDOR`.

---

## 6. Enroll and verify

The engine works on **192×192×3 RGB palm crops** (`ByteArray`, `n` crops
concatenated). Capturing and cropping the palm from the camera is done in your
app's camera pipeline — the bundled sample app (`PalmIDNative`) shows a complete
CameraX + ROI-crop implementation you can reuse.

### Enroll (registration)
Produces an **opaque, encrypted template**. Store the returned bytes as-is
(file, database, `SharedPreferences`); they contain no raw biometric data.

```kotlin
val template: ByteArray? = PalmEngine.enroll(
    cropsRgb = crops,   // n * 192*192*3
    n = n,
    hand = "right"      // or "left"
)
// persist `template` for this user
```

### Match (verification)
Compares fresh crops against a stored template entirely inside the engine; your
app only receives the score and the decision.

```kotlin
val result = PalmEngine.match(
    cropsRgb = probeCrops,
    n = n,
    template = storedTemplate,
    highSecurity = false    // true = stricter threshold
)
if (result != null && result.isMatch) {
    // verified
} else {
    // not a match
}
```

`match` returns a `Match`:

| Field | Meaning |
|-------|---------|
| `fused` | Combined match score |
| `deep` | Deep-embedding score |
| `code` | Palm-line code score |
| `threshold` | Decision threshold used |
| `isMatch` | `true` if `fused >= threshold` |

### Liveness (optional, if licensed)
```kotlin
if (PalmEngine.hasLiveness) {
    val live = PalmEngine.runLiveness(crops, n)   // per-crop live probabilities
}
```

### Shutdown
```kotlin
PalmEngine.close()   // frees the engine; call init again before reuse
```

---

## 7. Status codes

`PalmEngine.init(...)` returns one of:

| Status | Meaning | What to do |
|--------|---------|------------|
| `OK` | Engine ready | — |
| `BAD_FORMAT` | License string is malformed | Re-paste it; make sure it's one line, unaltered |
| `BAD_SIGNATURE` | License isn't a genuine MiniAiLive license | Use the exact string we sent; don't edit it |
| `APPID_MISMATCH` | License is for a different `applicationId` | Request a new license for your current `applicationId` |
| `EXPIRED` | License validity period has ended | Request a renewal |
| `CERT_MISMATCH` | Signing certificate doesn't match (cert-bound licenses) | Contact us with your signing certificate |
| `CONTAINER_ERROR` / `NO_MODEL` / `SESSION_ERROR` | Engine failed to load | Make sure you used the unmodified AAR; contact support |
| `UNKNOWN` | Unexpected | Contact support |

**Most common issue:** `APPID_MISMATCH`. It almost always means your
`applicationId` changed (e.g. a different build flavor or a typo) since the
license was issued. Send us the current `applicationId` and we'll reissue.

---

## 8. Notes

- **Privacy:** raw palm images and embeddings never leave the native engine.
  Stored templates are encrypted and opaque.
- **Camera:** request the `CAMERA` runtime permission before scanning, or the
  camera preview will be blank.
- **Devices:** use a physical device — emulators have no usable palm camera.
- **Do not modify the AAR.** Repackaging or altering it will cause the engine to
  fail to load.

---

## 9. Support

Questions, renewals, or a new `applicationId` license:
**MiniAiLive — `info@miniai.live`** (use the contact address provided with
your evaluation).

## About MiniAiLive
[MiniAiLive](https://www.miniai.live/) is a leading AI solutions company specializing in computer vision and machine learning technologies. We provide cutting-edge solutions for various industries, leveraging the power of AI to drive innovation and efficiency.

## Contact US
For any inquiries or questions, please contact us on [WhatsApp](https://wa.me/+19162702374).

<p align="center">
<a target="_blank" href="https://t.me/assam38"><img src="https://img.shields.io/badge/telegram-@MiniAiLive-blue.svg?logo=telegram" alt="www.miniai.live"></a>&emsp;
<a target="_blank" href="https://wa.me/+19162702374"><img src="https://img.shields.io/badge/whatsapp-MiniAiLive-blue.svg?logo=whatsapp" alt="www.miniai.live"></a>&emsp;
</p>
