<p align="center">
  <strong>English</strong> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

# MusicCut

**Open-source Android multitrack editor for recording, Kotlin DSP mixing, and optional on-device stem separation.**

[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Audio DSP](https://img.shields.io/badge/Audio-DSP-orange)](core/src/main/kotlin/com/musiccut/core/dsp)
[![CI](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml/badge.svg)](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

[Releases](https://github.com/homesweetlove/MusicCut/releases) · [CI](https://github.com/homesweetlove/MusicCut/actions)

</div>

MusicCut is a development preview. Core tests and debug APK builds run in GitHub Actions. Real-device recording, model downloads, and Google Drive sign-in still need device-side setup. Signed release APKs appear only after a private keystore is configured; see [docs/RELEASE.md](docs/RELEASE.md).

MusicCut is independent of Apple, Logic Pro, and the authors of the optional separation models. Product names describe compatibility or inspiration only.

## Audio pipeline

```mermaid
flowchart LR
    IN["Multitrack input / mic recording"] --> TL["Timeline edit"]
    TL --> SEP{"Optional stem separation"}
    SEP -->|skip| DSP["DSP insert chain"]
    SEP -->|"MDX-Net / HT-Demucs / spectral DSP"| STEMS["New stem tracks"]
    STEMS --> DSP
    DSP --> MIX["Mixer, Aux buses, master"]
    MIX --> OUT["Mixdown / WAV, MP3, AAC export"]
```

Import, Logic `.logicx` ZIP packages, the media browser, or a microphone take land on the timeline. Separation is optional and runs on dry region audio, then writes new tracks. Playback and bounce mix 32-bit float through track inserts, sends, Aux buses, and the master chain.

## Features

### Multitrack editing and recording
- Waveform timeline with bar/beat ruler, pinch zoom, snap, markers, and cycle playback
- Non-destructive split, cut, copy, paste, insert, ripple delete, join, fades, reverse, normalize, and undo/redo
- Arrangement sections that move every track and marker together
- Microphone recording with metronome, 1-bar count-in, overdub take folders, and take/range comping

### DSP effects and mixing
- 41 built-in insert plugins on tracks, Aux buses, and Stereo Out, with reorder, bypass, and presets
- EQ, dynamics, reverb, delay, modulation, distortion, filter, pitch, imaging, and utility processors
- Sidechain keys, summing stacks, groups, Pre/Post Aux sends, and automation with Latch write
- Flex Time / Flex Pitch, tempo detection, and LUFS export targets at -14 / -16 / -9 LUFS

### Optional on-device stem separation
Models are downloaded on request and are not bundled in the repository or APK.

| Engine | Result |
| --- | --- |
| UVR MDX-Net Voc FT | Vocals / instrumental via ONNX Runtime (~64 MB) |
| Kim Vocal 2 | Same MDX-Net pipeline, alternate vocal model |
| HT-Demucs 6-stem | Vocals, drums, bass, guitar, piano, other (~136 MB) |
| Fast spectral DSP | Stereo-center vocal / instrumental split, no model download |

### Files and sharing
- Export WAV 16/24/32-float, MP3 320/192 kbps, or M4A AAC; save locally or share
- Autosave about once a minute and reopen the last project on launch
- Best-effort Logic Pro `.logicx` import from a ZIP of the package
- Optional Google Drive upload with the `drive.file` scope after you create a matching Android OAuth client

## Tech stack

| Layer | Choice |
| --- | --- |
| Language | Kotlin 2.0.21, JVM 17 |
| UI | Jetpack Compose, Material 3 |
| Android | minSdk 26, compileSdk / targetSdk 35, AGP 8.7.3, Gradle 8.11.1 |
| Audio I/O | `AudioRecord`, `AudioTrack`, MediaCodec decode, AAC encode |
| DSP core | Pure Kotlin FFT, biquad/SVF, delay, convolution, loudness, time/pitch |
| Separation | ONNX Runtime 1.20.0 for MDX-Net and HT-Demucs |
| Export | 32-bit float WAV project storage, jump3r MP3, AAC |
| Optional cloud | Google Identity authorization + Drive REST v3 |

## Build and quickstart

Requires **JDK 17** and **Android SDK 35**. A local debug build does not need Google credentials or a release keystore.

### Android Studio
1. Install Android Studio with Android SDK Platform 35 and a JDK 17 Gradle JVM.
2. Open this repository root, the directory that contains `settings.gradle.kts`.
3. Let Gradle sync finish. Android Studio writes `local.properties` with `sdk.dir`.
4. Run the `app` configuration on a device or emulator with API 26 or newer.

### Command line
Point Gradle at the SDK, then run the same tasks as CI:

```bash
git clone https://github.com/homesweetlove/MusicCut.git
cd MusicCut
export ANDROID_HOME="$HOME/Android/Sdk"   # or set sdk.dir in local.properties
./gradlew :core:test :app:assembleDebug
```

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

Development APKs from [Android CI](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml) use the `musiccut-debug-apk` artifact and ephemeral debug signing. A later debug build may require uninstalling the previous one. Back up projects first.

Signed releases are documented in [docs/RELEASE.md](docs/RELEASE.md). Google Drive needs the Drive API plus an Android OAuth client for package `com.musiccut.app` and **your** signing certificate SHA-1.

## Project structure

```
core/     Pure Kotlin engine, no Android dependency; JVM unit tests
  audio/        AudioBuffer, WAV codec, resampler, MP3 encoder
  dsp/          FFT, filters, delay, convolution, loudness, time/pitch
  edit/         Non-destructive edits, takes, undo
  engine/       Mixer, metronome, offline bounce
  plugin/       Plugin API, registry, 41 built-in effects
  project/      Project / track / region model and source pool
  separation/   Spectral DSP, MDX-Net, HT-Demucs
app/      Android application (Jetpack Compose)
  audio/        Decode, playback, record, AAC encode
  data/         Project store, media browser, model download, Logic import
  drive/        Google authorization and Drive upload
  ui/           Timeline, mixer, plugin editors, DAW screen
docs/     Release signing checklist
```

Playback mixes on a dedicated high-priority thread. Project audio is stored as 32-bit float WAV so repeated edits stay lossless.

## License and third-party material

MusicCut source is licensed under [Apache License 2.0](LICENSE). Optional model weights, trademarks, and dependency licenses are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Process only audio you are authorized to edit. Security reports belong in [SECURITY.md](SECURITY.md), not in a public issue.
