# Demeter Capture

Demeter Capture is the local-first handheld field studio for capturing immutable originals and shaping editable drafts for Demeter on Mac.

This repository distributes **binary release artifacts only**. It contains no proprietary source code.

## Download and install

Version 1.0.0 is an Apple Silicon **iOS Simulator** build, not a physical-device or App Store build.

1. Download `Demeter-Capture-1.0.0-iOS-26-Simulator-arm64.zip` from Releases.
2. Verify it against the accompanying SHA-256 file.
3. Extract the ZIP.
4. Install it into a booted iOS 26 Simulator:

```sh
xcrun simctl install booted DemeterCapture.app
```

## Capture modes

- Material — photos to editable PBR drafts
- World Sample — material, sound, notes, and context
- Sound Effect, Voice, and Soundscape — immutable 48 kHz / 24-bit mono takes with desktop edit recipes
- Performance Capture — coefficient and synchronized-audio drafts without stored face video
- Object Scan — Object Capture carrier or explicitly qualified guided photo orbit
- Room Reference — RoomPlan carrier or explicitly qualified measured-reference fallback

Drafts remain local-first and nondestructive. Originals are immutable; recipes, warnings, provenance, payload hashes, and project identity travel with the package. Captures can be organized in Library and queued for a project-linked Mac.

## Verification

Version 1.0.0 is built from source identity `61c1114ac938b998f16fd363fd5c9408d606ddaf`.

ZIP SHA-256:

```text
8462307b837a1060bd4380d95cc2d00c03eff440b576d45524b12f727ce90fef
```

This release is arm64, Simulator-only, ad-hoc signed, and not installable on a physical iPhone or iPad. Simulator fixtures are nonphysical and do not prove camera, microphone, TrueDepth, Object Capture, RoomPlan, LiDAR, or two-device Nearby behavior.

