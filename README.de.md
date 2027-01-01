<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <strong>Deutsch</strong> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

# MusicCut

**Open-Source-Android-Mehrspur-Editor für Aufnahme, Kotlin-DSP-Mixing und optionale On-Device-Stem-Trennung.**

[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Audio DSP](https://img.shields.io/badge/Audio-DSP-orange)](core/src/main/kotlin/com/musiccut/core/dsp)
[![CI](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml/badge.svg)](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

[Releases](https://github.com/homesweetlove/MusicCut/releases) · [CI](https://github.com/homesweetlove/MusicCut/actions)

</div>

MusicCut ist eine Entwicklungsvorschau. Kerntests und Debug-APK-Builds laufen in GitHub Actions. Aufnahme auf echten Geräten, Modell-Downloads und die Google-Drive-Anmeldung benötigen weiterhin eine geräteseitige Einrichtung. Signierte Release-APKs erscheinen erst, nachdem ein privater Keystore konfiguriert wurde; siehe [docs/RELEASE.md](docs/RELEASE.md).

MusicCut ist unabhängig von Apple, Logic Pro und den Autoren der optionalen Trennmodelle. Produktnamen beschreiben nur Kompatibilität oder Inspiration.

## Audio-Pipeline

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

Import, Logic-`.logicx`-ZIP-Pakete, der Medienbrowser oder eine Mikrofonaufnahme landen auf der Timeline. Die Trennung ist optional und läuft auf trockenem Regionsaudio; danach schreibt sie neue Spuren. Wiedergabe und Bounce mischen 32-bit float über Spur-Inserts, Sends, Aux-Busse und die Master-Kette.

## Funktionen

### Mehrspurbearbeitung und Aufnahme
- Wellenform-Timeline mit Takt-/Schlag-Lineal, Pinch-Zoom, Snap, Markern und Cycle-Wiedergabe
- Nicht-destruktives Teilen, Schneiden, Kopieren, Einfügen, Einsetzen, Ripple-Löschen, Verbinden, Fades, Umkehren, Normalisieren sowie Rückgängig/Wiederholen
- Arrangement-Abschnitte, die jede Spur und jeden Marker gemeinsam verschieben
- Mikrofonaufnahme mit Metronom, 1-Takt-Count-in, Overdub-Take-Ordnern und Take-/Bereichs-Comping

### DSP-Effekte und Mixing
- 41 integrierte Insert-Plugins auf Spuren, Aux-Bussen und Stereo Out, mit Umsortieren, Bypass und Presets
- EQ-, Dynamik-, Hall-, Delay-, Modulations-, Distortion-, Filter-, Pitch-, Imaging- und Utility-Prozessoren
- Sidechain-Keys, Summing-Stacks, Gruppen, Pre/Post-Aux-Sends und Automation mit Latch-Schreiben
- Flex Time / Flex Pitch, Tempoerkennung und LUFS-Exportziele bei -14 / -16 / -9 LUFS

### Optionale On-Device-Stem-Trennung
Modelle werden auf Anfrage heruntergeladen und sind weder im Repository noch im APK enthalten.

| Engine | Ergebnis |
| --- | --- |
| UVR MDX-Net Voc FT | Gesang / Instrumental über ONNX Runtime (~64 MB) |
| Kim Vocal 2 | Dieselbe MDX-Net-Pipeline, alternatives Gesangsmodell |
| HT-Demucs 6-stem | Gesang, Schlagzeug, Bass, Gitarre, Klavier, Sonstiges (~136 MB) |
| Fast spectral DSP | Stereo-Center-Trennung von Gesang / Instrumental, ohne Modell-Download |

### Dateien und Teilen
- Export als WAV 16/24/32-float, MP3 320/192 kbps oder M4A AAC; lokal speichern oder teilen
- Automatisches Speichern etwa einmal pro Minute und erneutes Öffnen des letzten Projekts beim Start
- Best-Effort-Import von Logic Pro `.logicx` aus einem ZIP des Pakets
- Optionaler Google-Drive-Upload mit dem Bereich `drive.file`, nachdem Sie einen passenden Android-OAuth-Client erstellt haben

## Tech-Stack

| Schicht | Wahl |
| --- | --- |
| Language | Kotlin 2.0.21, JVM 17 |
| UI | Jetpack Compose, Material 3 |
| Android | minSdk 26, compileSdk / targetSdk 35, AGP 8.7.3, Gradle 8.11.1 |
| Audio I/O | `AudioRecord`, `AudioTrack`, MediaCodec decode, AAC encode |
| DSP core | Pure Kotlin FFT, biquad/SVF, delay, convolution, loudness, time/pitch |
| Separation | ONNX Runtime 1.20.0 for MDX-Net and HT-Demucs |
| Export | 32-bit float WAV project storage, jump3r MP3, AAC |
| Optional cloud | Google Identity authorization + Drive REST v3 |

## Build und Schnellstart

Erfordert **JDK 17** und **Android SDK 35**. Ein lokaler Debug-Build benötigt weder Google-Anmeldedaten noch einen Release-Keystore.

### Android Studio
1. Installieren Sie Android Studio mit Android SDK Platform 35 und einer JDK-17-Gradle-JVM.
2. Öffnen Sie das Stammverzeichnis dieses Repositorys, das Verzeichnis mit `settings.gradle.kts`.
3. Lassen Sie die Gradle-Synchronisierung abschließen. Android Studio schreibt `local.properties` mit `sdk.dir`.
4. Führen Sie die Konfiguration `app` auf einem Gerät oder Emulator mit API 26 oder neuer aus.

### Kommandozeile
Richten Sie Gradle auf das SDK aus und führen Sie dieselben Aufgaben wie CI aus:

```bash
git clone https://github.com/homesweetlove/MusicCut.git
cd MusicCut
export ANDROID_HOME="$HOME/Android/Sdk"   # or set sdk.dir in local.properties
./gradlew :core:test :app:assembleDebug
```

Das Debug-APK wird nach `app/build/outputs/apk/debug/app-debug.apk` geschrieben.

Entwicklungs-APKs von [Android CI](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml) verwenden das Artefakt `musiccut-debug-apk` und eine kurzlebige Debug-Signatur. Ein späterer Debug-Build kann das Deinstallieren des vorherigen erfordern. Sichern Sie Projekte zuerst.

Signierte Releases sind in [docs/RELEASE.md](docs/RELEASE.md) dokumentiert. Google Drive benötigt die Drive API sowie einen Android-OAuth-Client für das Paket `com.musiccut.app` und **Ihr** Signaturzertifikat SHA-1.

## Projektstruktur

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

Die Wiedergabe mischt auf einem eigenen Thread mit hoher Priorität. Projektaudio wird als 32-bit-float-WAV gespeichert, damit wiederholte Bearbeitungen verlustfrei bleiben.

## Lizenz und Material Dritter

Der MusicCut-Quellcode ist unter der [Apache License 2.0](LICENSE) lizenziert. Optionale Modellgewichte, Marken und Abhängigkeitslizenzen sind in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) aufgeführt. Verarbeiten Sie nur Audio, zu dessen Bearbeitung Sie berechtigt sind. Sicherheitsmeldungen gehören in [SECURITY.md](SECURITY.md), nicht in ein öffentliches Issue.
