# PhoneCheck Pro

An Android app that runs a full hardware inspection on a phone and returns a pass or fail for every part, ending in a device health certificate. Built for anyone buying, selling or servicing a used device: instead of trusting what the phone says about itself, you test it.

## What it checks

- **Biometric and fingerprint**
- **Audio and microphone**
- **Battery**: live telemetry (charge level, health status, estimated health, temperature, voltage, current and power, design capacity against estimated full capacity) plus a 15-second stress test that catches a weak battery whose voltage or percentage drops under load.
- **Sensors and vibration**
- **Volume and power buttons**
- **Dead pixels and burn-in**: full colour cycle over the whole screen
- **Touch grid**: 180 points to swipe, auto-passes when all of them are covered, so dead zones show up
- **Cameras and flash**: every rear and front lens with lens switching, an LED flash test, and the sensor list the phone actually reports, with megapixels and focal length
- **CPU benchmark**: heavy math across all cores for a single-core and multi-core score plus a device tier, which exposes a fake processor or severe thermal throttling

## The result

Each test passes or fails, and the app produces a **Used Device Health Certificate**: model, OS version, RAM, storage, processor, GPU, battery health and CPU scores, then a line per component, an overall score such as 8 of 9, and a verdict like "Excellent - Factory Condition" or "Fair - Needs Service". It is meant to be shown to, or sent to, the other side of a sale.

## Interface

Arabic and English, with right-to-left and left-to-right layouts.

## Built with

Kotlin, native Android.

## Status

Finished and in testing. Waiting on the Google Play developer account before publishing.

## Privacy policy

The privacy policy that Google Play and the Samsung Galaxy Store require is published from this repository as `index.html`. The app source is private.

---

By [Beshoy Ayad](https://www.linkedin.com/in/beshoy-ayad/).
