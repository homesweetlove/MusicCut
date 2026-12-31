<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <strong>Español</strong> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

# MusicCut

**Editor multipista de código abierto para Android, orientado a la grabación, la mezcla DSP en Kotlin y la separación opcional de stems en el dispositivo.**

[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Audio DSP](https://img.shields.io/badge/Audio-DSP-orange)](core/src/main/kotlin/com/musiccut/core/dsp)
[![CI](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml/badge.svg)](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

[Releases](https://github.com/homesweetlove/MusicCut/releases) · [CI](https://github.com/homesweetlove/MusicCut/actions)

</div>

MusicCut es una vista previa de desarrollo. Las pruebas del núcleo y las compilaciones del APK de depuración se ejecutan en GitHub Actions. La grabación en dispositivos reales, las descargas de modelos y el inicio de sesión de Google Drive aún requieren configuración en el dispositivo. Los APK de lanzamiento firmados solo aparecen después de configurar un almacén de claves privado; consulte [docs/RELEASE.md](docs/RELEASE.md).

MusicCut es independiente de Apple, Logic Pro y de los autores de los modelos de separación opcionales. Los nombres de producto solo describen compatibilidad o inspiración.

## Canal de audio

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

La importación, los paquetes ZIP de Logic `.logicx`, el navegador de medios o una toma de micrófono llegan a la línea de tiempo. La separación es opcional y se ejecuta sobre el audio seco de la región; después escribe pistas nuevas. La reproducción y el bounce mezclan en 32-bit float a través de los inserts de pista, los envíos, los buses Aux y la cadena master.

## Funciones

### Edición multipista y grabación
- Línea de tiempo con forma de onda, regla de compás/tiempo, zoom por pellizco, ajuste, marcadores y reproducción en ciclo
- División, corte, copia, pegado, inserción, eliminación con ripple, unión, fundidos, inversión, normalización y deshacer/rehacer no destructivos
- Secciones de arreglo que mueven juntas todas las pistas y marcadores
- Grabación por micrófono con metrónomo, cuenta atrás de 1 compás, carpetas de tomas de overdub y composición de tomas/rangos

### Efectos DSP y mezcla
- 41 plugins de insert integrados en pistas, buses Aux y Stereo Out, con reordenación, bypass y presets
- Procesadores de EQ, dinámica, reverberación, delay, modulación, distorsión, filtro, tono, imagen y utilidad
- Claves de sidechain, pilas de suma, grupos, envíos Aux Pre/Post y automatización con escritura Latch
- Flex Time / Flex Pitch, detección de tempo y objetivos de exportación LUFS en -14 / -16 / -9 LUFS

### Separación opcional de stems en el dispositivo
Los modelos se descargan bajo petición y no se incluyen en el repositorio ni en el APK.

| Motor | Resultado |
| --- | --- |
| UVR MDX-Net Voc FT | Voces / instrumental mediante ONNX Runtime (~64 MB) |
| Kim Vocal 2 | El mismo canal MDX-Net, modelo vocal alternativo |
| HT-Demucs 6-stem | Voces, batería, bajo, guitarra, piano, otros (~136 MB) |
| Fast spectral DSP | División de voz / instrumental por centro estéreo, sin descarga de modelo |

### Archivos y uso compartido
- Exportar WAV 16/24/32-float, MP3 320/192 kbps o M4A AAC; guardar en local o compartir
- Autoguardado aproximadamente una vez por minuto y reapertura del último proyecto al iniciar
- Importación de Logic Pro `.logicx` con el mejor esfuerzo posible desde un ZIP del paquete
- Carga opcional a Google Drive con el ámbito `drive.file` después de crear un cliente OAuth de Android coincidente

## Pila tecnológica

| Capa | Elección |
| --- | --- |
| Language | Kotlin 2.0.21, JVM 17 |
| UI | Jetpack Compose, Material 3 |
| Android | minSdk 26, compileSdk / targetSdk 35, AGP 8.7.3, Gradle 8.11.1 |
| Audio I/O | `AudioRecord`, `AudioTrack`, MediaCodec decode, AAC encode |
| DSP core | Pure Kotlin FFT, biquad/SVF, delay, convolution, loudness, time/pitch |
| Separation | ONNX Runtime 1.20.0 for MDX-Net and HT-Demucs |
| Export | 32-bit float WAV project storage, jump3r MP3, AAC |
| Optional cloud | Google Identity authorization + Drive REST v3 |

## Compilación e inicio rápido

Requiere **JDK 17** y **Android SDK 35**. Una compilación de depuración local no necesita credenciales de Google ni un almacén de claves de lanzamiento.

### Android Studio
1. Instale Android Studio con Android SDK Platform 35 y una JVM de Gradle JDK 17.
2. Abra la raíz de este repositorio, el directorio que contiene `settings.gradle.kts`.
3. Deje que termine la sincronización de Gradle. Android Studio escribe `local.properties` con `sdk.dir`.
4. Ejecute la configuración `app` en un dispositivo o emulador con API 26 o posterior.

### Línea de comandos
Indique a Gradle la ruta del SDK y ejecute las mismas tareas que CI:

```bash
git clone https://github.com/homesweetlove/MusicCut.git
cd MusicCut
export ANDROID_HOME="$HOME/Android/Sdk"   # or set sdk.dir in local.properties
./gradlew :core:test :app:assembleDebug
```

El APK de depuración se escribe en `app/build/outputs/apk/debug/app-debug.apk`.

Los APK de desarrollo de [Android CI](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml) usan el artefacto `musiccut-debug-apk` y una firma de depuración efímera. Una compilación de depuración posterior puede requerir desinstalar la anterior. Haga una copia de seguridad de los proyectos primero.

Los lanzamientos firmados están documentados en [docs/RELEASE.md](docs/RELEASE.md). Google Drive necesita la Drive API más un cliente OAuth de Android para el paquete `com.musiccut.app` y el SHA-1 de **su** certificado de firma.

## Estructura del proyecto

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

La reproducción mezcla en un hilo dedicado de alta prioridad. El audio del proyecto se almacena como WAV de 32-bit float para que las ediciones repetidas sigan siendo sin pérdida.

## Licencia y material de terceros

El código fuente de MusicCut está licenciado bajo [Apache License 2.0](LICENSE). Los pesos de modelos opcionales, las marcas y las licencias de dependencias se enumeran en [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Procese solo audio que esté autorizado a editar. Los informes de seguridad corresponden a [SECURITY.md](SECURITY.md), no a un issue público.
