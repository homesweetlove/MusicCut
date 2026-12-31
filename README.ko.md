<p align="center">
  <a href="./README.md">English</a> |
  <strong>한국어</strong> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

# MusicCut

**녹음, Kotlin DSP 믹싱, 선택적 온디바이스 스템 분리를 위한 오픈소스 Android 멀티트랙 편집기.**

[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Audio DSP](https://img.shields.io/badge/Audio-DSP-orange)](core/src/main/kotlin/com/musiccut/core/dsp)
[![CI](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml/badge.svg)](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

[Releases](https://github.com/homesweetlove/MusicCut/releases) · [CI](https://github.com/homesweetlove/MusicCut/actions)

</div>

MusicCut은 개발 프리뷰입니다. 코어 테스트와 디버그 APK 빌드는 GitHub Actions에서 실행됩니다. 실제 기기 녹음, 모델 다운로드, Google Drive 로그인은 여전히 기기 측 설정이 필요합니다. 서명된 릴리스 APK는 비공개 키스토어가 구성된 뒤에만 제공됩니다. [docs/RELEASE.md](docs/RELEASE.md)를 참고하세요.

MusicCut은 Apple, Logic Pro, 선택적 분리 모델 작성자와 무관합니다. 제품명은 호환성 또는 영감을 설명하기 위해서만 사용합니다.

## 오디오 파이프라인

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

가져오기, Logic `.logicx` ZIP 패키지, 미디어 브라우저, 또는 마이크 테이크가 타임라인에 올라갑니다. 분리는 선택 사항이며 드라이 리전 오디오에서 실행된 뒤 새 트랙을 기록합니다. 재생과 바운스는 트랙 인서트, 센드, Aux 버스, 마스터 체인을 거쳐 32-bit float로 믹스합니다.

## 기능

### 멀티트랙 편집 및 녹음
- 마디/박자 눈금자, 핀치 줌, 스냅, 마커, 사이클 재생이 있는 파형 타임라인
- 비파괴 분할, 자르기, 복사, 붙여넣기, 삽입, 리플 삭제, 합치기, 페이드, 리버스, 노멀라이즈, 실행 취소/다시 실행
- 모든 트랙과 마커를 함께 이동하는 편곡 섹션
- 메트로놈, 1마디 카운트인, 오버더브 테이크 폴더, 테이크/구간 컴핑이 있는 마이크 녹음

### DSP 효과 및 믹싱
- 트랙, Aux 버스, Stereo Out에 41개의 내장 인서트 플러그인. 순서 변경, 바이패스, 프리셋 지원
- EQ, 다이내믹스, 리버브, 딜레이, 모듈레이션, 디스토션, 필터, 피치, 이미징, 유틸리티 프로세서
- 사이드체인 키, 서밍 스택, 그룹, Pre/Post Aux 센드, Latch 쓰기가 있는 오토메이션
- Flex Time / Flex Pitch, 템포 감지, -14 / -16 / -9 LUFS의 LUFS 내보내기 목표

### 선택적 온디바이스 스템 분리
모델은 요청 시 다운로드되며 저장소나 APK에 포함되지 않습니다.

| 엔진 | 결과 |
| --- | --- |
| UVR MDX-Net Voc FT | ONNX Runtime을 통한 보컬 / 반주 (~64 MB) |
| Kim Vocal 2 | 동일한 MDX-Net 파이프라인, 대체 보컬 모델 |
| HT-Demucs 6-stem | 보컬, 드럼, 베이스, 기타, 피아노, 그 외 (~136 MB) |
| Fast spectral DSP | 스테레오 센터 보컬 / 반주 분리, 모델 다운로드 없음 |

### 파일 및 공유
- WAV 16/24/32-float, MP3 320/192 kbps, 또는 M4A AAC로 내보내기. 로컬 저장 또는 공유
- 약 1분마다 자동 저장하고 실행 시 마지막 프로젝트를 다시 열기
- 패키지 ZIP에서 Logic Pro `.logicx` 최선 노력 가져오기
- 일치하는 Android OAuth 클라이언트를 만든 뒤 `drive.file` 범위로 선택적 Google Drive 업로드

## 기술 스택

| 계층 | 선택 |
| --- | --- |
| Language | Kotlin 2.0.21, JVM 17 |
| UI | Jetpack Compose, Material 3 |
| Android | minSdk 26, compileSdk / targetSdk 35, AGP 8.7.3, Gradle 8.11.1 |
| Audio I/O | `AudioRecord`, `AudioTrack`, MediaCodec decode, AAC encode |
| DSP core | Pure Kotlin FFT, biquad/SVF, delay, convolution, loudness, time/pitch |
| Separation | ONNX Runtime 1.20.0 for MDX-Net and HT-Demucs |
| Export | 32-bit float WAV project storage, jump3r MP3, AAC |
| Optional cloud | Google Identity authorization + Drive REST v3 |

## 빌드 및 빠른 시작

**JDK 17**과 **Android SDK 35**가 필요합니다. 로컬 디버그 빌드에는 Google 자격 증명이나 릴리스 키스토어가 필요하지 않습니다.

### Android Studio
1. Android SDK Platform 35와 JDK 17 Gradle JVM이 포함된 Android Studio를 설치합니다.
2. `settings.gradle.kts`가 있는 이 저장소 루트를 엽니다.
3. Gradle 동기화가 끝날 때까지 기다립니다. Android Studio가 `sdk.dir`이 포함된 `local.properties`를 작성합니다.
4. API 26 이상인 기기 또는 에뮬레이터에서 `app` 구성을 실행합니다.

### 명령줄
Gradle이 SDK를 가리키도록 한 뒤, CI와 동일한 작업을 실행합니다.

```bash
git clone https://github.com/homesweetlove/MusicCut.git
cd MusicCut
export ANDROID_HOME="$HOME/Android/Sdk"   # or set sdk.dir in local.properties
./gradlew :core:test :app:assembleDebug
```

디버그 APK는 `app/build/outputs/apk/debug/app-debug.apk`에 기록됩니다.

[Android CI](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml)의 개발용 APK는 `musiccut-debug-apk` 아티팩트와 임시 디버그 서명을 사용합니다. 이후 디버그 빌드는 이전 빌드를 제거해야 할 수 있습니다. 먼저 프로젝트를 백업하세요.

서명된 릴리스는 [docs/RELEASE.md](docs/RELEASE.md)에 문서화되어 있습니다. Google Drive에는 Drive API와 패키지 `com.musiccut.app` 및 **사용자의** 서명 인증서 SHA-1용 Android OAuth 클라이언트가 필요합니다.

## 프로젝트 구조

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

재생은 전용 고우선순위 스레드에서 믹스합니다. 프로젝트 오디오는 32-bit float WAV로 저장되어 반복 편집에도 손실이 없습니다.

## 라이선스 및 서드파티 자료

MusicCut 소스는 [Apache License 2.0](LICENSE)으로 라이선스됩니다. 선택적 모델 가중치, 상표, 의존성 라이선스는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)에 나열되어 있습니다. 편집 권한이 있는 오디오만 처리하세요. 보안 보고는 공개 이슈가 아니라 [SECURITY.md](SECURITY.md)에 작성합니다.
