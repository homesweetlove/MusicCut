<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <strong>Français</strong>
</p>

<div align="center">

# MusicCut

**Éditeur multipiste Android open source pour l'enregistrement, le mixage DSP en Kotlin et la séparation optionnelle de stems sur l'appareil.**

[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Audio DSP](https://img.shields.io/badge/Audio-DSP-orange)](core/src/main/kotlin/com/musiccut/core/dsp)
[![CI](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml/badge.svg)](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

[Releases](https://github.com/homesweetlove/MusicCut/releases) · [CI](https://github.com/homesweetlove/MusicCut/actions)

</div>

MusicCut est un aperçu de développement. Les tests du cœur et les builds d'APK de débogage s'exécutent dans GitHub Actions. L'enregistrement sur appareil réel, les téléchargements de modèles et la connexion Google Drive nécessitent encore une configuration côté appareil. Les APK de version signés n'apparaissent qu'après la configuration d'un keystore privé ; voir [docs/RELEASE.md](docs/RELEASE.md).

MusicCut est indépendant d'Apple, de Logic Pro et des auteurs des modèles de séparation optionnels. Les noms de produits décrivent uniquement la compatibilité ou l'inspiration.

## Chaîne audio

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

L'import, les paquets ZIP Logic `.logicx`, le navigateur de médias ou une prise micro arrivent sur la timeline. La séparation est optionnelle et s'exécute sur l'audio sec de la région, puis écrit de nouvelles pistes. La lecture et le bounce mixent en 32-bit float à travers les inserts de piste, les envois, les bus Aux et la chaîne master.

## Fonctionnalités

### Édition multipiste et enregistrement
- Timeline de forme d'onde avec règle mesures/temps, zoom par pincement, aimantation, marqueurs et lecture en cycle
- Découpe, coupe, copie, collage, insertion, suppression ripple, jonction, fondus, inversion, normalisation et annuler/rétablir non destructifs
- Sections d'arrangement qui déplacent ensemble toutes les pistes et tous les marqueurs
- Enregistrement micro avec métronome, décompte d'1 mesure, dossiers de prises d'overdub et compilation de prises/plages

### Effets DSP et mixage
- 41 plugins d'insert intégrés sur les pistes, les bus Aux et Stereo Out, avec réordonnancement, bypass et presets
- Processeurs d'EQ, de dynamique, de réverbération, de delay, de modulation, de distorsion, de filtre, de hauteur, d'image et d'utilitaires
- Clés de sidechain, piles de sommation, groupes, envois Aux Pre/Post et automatisation avec écriture Latch
- Flex Time / Flex Pitch, détection de tempo et cibles d'export LUFS à -14 / -16 / -9 LUFS

### Séparation optionnelle de stems sur l'appareil
Les modèles sont téléchargés à la demande et ne sont pas inclus dans le dépôt ni dans l'APK.

| Moteur | Résultat |
| --- | --- |
| UVR MDX-Net Voc FT | Voix / instrumental via ONNX Runtime (~64 MB) |
| Kim Vocal 2 | Même chaîne MDX-Net, modèle vocal alternatif |
| HT-Demucs 6-stem | Voix, batterie, basse, guitare, piano, autre (~136 MB) |
| Fast spectral DSP | Séparation voix / instrumental par centre stéréo, sans téléchargement de modèle |

### Fichiers et partage
- Export WAV 16/24/32-float, MP3 320/192 kbps ou M4A AAC ; enregistrement local ou partage
- Enregistrement automatique environ une fois par minute et réouverture du dernier projet au lancement
- Import au mieux de Logic Pro `.logicx` à partir d'un ZIP du paquet
- Téléversement optionnel vers Google Drive avec la portée `drive.file` après création d'un client OAuth Android correspondant

## Pile technique

| Couche | Choix |
| --- | --- |
| Language | Kotlin 2.0.21, JVM 17 |
| UI | Jetpack Compose, Material 3 |
| Android | minSdk 26, compileSdk / targetSdk 35, AGP 8.7.3, Gradle 8.11.1 |
| Audio I/O | `AudioRecord`, `AudioTrack`, MediaCodec decode, AAC encode |
| DSP core | Pure Kotlin FFT, biquad/SVF, delay, convolution, loudness, time/pitch |
| Separation | ONNX Runtime 1.20.0 for MDX-Net and HT-Demucs |
| Export | 32-bit float WAV project storage, jump3r MP3, AAC |
| Optional cloud | Google Identity authorization + Drive REST v3 |

## Compilation et démarrage rapide

Nécessite **JDK 17** et **Android SDK 35**. Un build de débogage local n'a besoin ni d'identifiants Google ni d'un keystore de version.

### Android Studio
1. Installez Android Studio avec Android SDK Platform 35 et une JVM Gradle JDK 17.
2. Ouvrez la racine de ce dépôt, le répertoire qui contient `settings.gradle.kts`.
3. Laissez la synchronisation Gradle se terminer. Android Studio écrit `local.properties` avec `sdk.dir`.
4. Exécutez la configuration `app` sur un appareil ou un émulateur avec l'API 26 ou plus récente.

### Ligne de commande
Pointez Gradle vers le SDK, puis exécutez les mêmes tâches que la CI :

```bash
git clone https://github.com/homesweetlove/MusicCut.git
cd MusicCut
export ANDROID_HOME="$HOME/Android/Sdk"   # or set sdk.dir in local.properties
./gradlew :core:test :app:assembleDebug
```

L'APK de débogage est écrit dans `app/build/outputs/apk/debug/app-debug.apk`.

Les APK de développement issus de [Android CI](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml) utilisent l'artefact `musiccut-debug-apk` et une signature de débogage éphémère. Un build de débogage ultérieur peut nécessiter de désinstaller le précédent. Sauvegardez d'abord les projets.

Les versions signées sont documentées dans [docs/RELEASE.md](docs/RELEASE.md). Google Drive nécessite la Drive API ainsi qu'un client OAuth Android pour le paquet `com.musiccut.app` et le SHA-1 de **votre** certificat de signature.

## Structure du projet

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

La lecture mixe sur un thread dédié à haute priorité. L'audio du projet est stocké en WAV 32-bit float afin que les éditions répétées restent sans perte.

## Licence et éléments tiers

Le code source de MusicCut est sous licence [Apache License 2.0](LICENSE). Les poids de modèles optionnels, les marques et les licences des dépendances sont listés dans [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Traitez uniquement l'audio que vous êtes autorisé à éditer. Les signalements de sécurité doivent aller dans [SECURITY.md](SECURITY.md), et non dans un ticket public.
