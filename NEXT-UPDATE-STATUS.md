# Next update status — 11 December 2026

This ZIP is the full current source package, with the Android 37 / AndroidX Core 1.19.1 build metadata correction.

## Must still be implemented
- A separate cloud video transport (WebRTC with ICE signalling and STUN/TURN configuration) from the Android app's real MediaProjection capture output to the NEW AppPilot Admin panel.
- New Admin-native video viewer that does not use the old local HTTPS controller URL or iframe.
- Pointer overlay and correctly mapped tap coordinates over that video surface, plus an on-screen keyboard connected to AppPilot command delivery.
- Keep legacy Connection A and any view-only Connection B policy explicitly separate.

The existing Admin local preview is the old local HTTPS/PIN controller and must not be described as the requested cloud stream. Do not remove the old controller to make room for the new implementation.

## Build verification
Android compileSdk and CI SDK installation now target 37, and AndroidX Core KTX is 1.19.1. This is a source-level correction only; GitHub Actions must confirm whether the current AGP/Gradle combination builds successfully.
