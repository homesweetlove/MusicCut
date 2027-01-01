<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <strong>简体中文</strong> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

# MusicCut

**用于录音、Kotlin DSP 混音以及可选设备端分轨分离的开源 Android 多轨编辑器。**

[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Audio DSP](https://img.shields.io/badge/Audio-DSP-orange)](core/src/main/kotlin/com/musiccut/core/dsp)
[![CI](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml/badge.svg)](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

[Releases](https://github.com/homesweetlove/MusicCut/releases) · [CI](https://github.com/homesweetlove/MusicCut/actions)

</div>

MusicCut 是开发预览版。核心测试和调试 APK 构建在 GitHub Actions 中运行。真机录音、模型下载和 Google Drive 登录仍需要在设备端完成设置。签名发布 APK 仅在配置私有密钥库之后才会提供；请参阅 [docs/RELEASE.md](docs/RELEASE.md)。

MusicCut 与 Apple、Logic Pro 以及可选分离模型的作者无关。产品名称仅用于说明兼容性或灵感来源。

## 音频管线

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

导入、Logic `.logicx` ZIP 包、媒体浏览器或麦克风录音会出现在时间线上。分离是可选的，作用于干声区域音频，然后写入新轨道。播放和缩混会以 32-bit float 经过轨道插入效果、发送、Aux 总线和主控链路进行混音。

## 功能

### 多轨编辑与录音
- 带小节/拍号标尺、双指缩放、吸附、标记和循环播放的波形时间线
- 非破坏性的分割、剪切、复制、粘贴、插入、波纹删除、合并、淡入淡出、反转、标准化以及撤销/重做
- 可同时移动所有轨道和标记的编曲段落
- 带节拍器、1 小节预备拍、叠录录音文件夹以及录音/区间合成的麦克风录音

### DSP 效果与混音
- 轨道、Aux 总线和 Stereo Out 上的 41 个内置插入插件，支持重新排序、旁路和预设
- EQ、动态、混响、延迟、调制、失真、滤波、音高、声像和实用处理器
- 侧链键、求和堆栈、编组、Pre/Post Aux 发送，以及带 Latch 写入的自动化
- Flex Time / Flex Pitch、速度检测，以及 -14 / -16 / -9 LUFS 的 LUFS 导出目标

### 可选的设备端分轨分离
模型按需下载，不会打包进仓库或 APK。

| 引擎 | 结果 |
| --- | --- |
| UVR MDX-Net Voc FT | 通过 ONNX Runtime 分离人声 / 伴奏 (~64 MB) |
| Kim Vocal 2 | 相同的 MDX-Net 管线，备用的人声模型 |
| HT-Demucs 6-stem | 人声、鼓、贝斯、吉他、钢琴、其他 (~136 MB) |
| Fast spectral DSP | 立体声中心人声 / 伴奏分离，无需下载模型 |

### 文件与分享
- 导出 WAV 16/24/32-float、MP3 320/192 kbps 或 M4A AAC；本地保存或分享
- 大约每分钟自动保存，并在启动时重新打开上次的项目
- 从软件包 ZIP 尽力导入 Logic Pro `.logicx`
- 创建匹配的 Android OAuth 客户端后，使用 `drive.file` 范围进行可选的 Google Drive 上传

## 技术栈

| 层级 | 选择 |
| --- | --- |
| Language | Kotlin 2.0.21, JVM 17 |
| UI | Jetpack Compose, Material 3 |
| Android | minSdk 26, compileSdk / targetSdk 35, AGP 8.7.3, Gradle 8.11.1 |
| Audio I/O | `AudioRecord`, `AudioTrack`, MediaCodec decode, AAC encode |
| DSP core | Pure Kotlin FFT, biquad/SVF, delay, convolution, loudness, time/pitch |
| Separation | ONNX Runtime 1.20.0 for MDX-Net and HT-Demucs |
| Export | 32-bit float WAV project storage, jump3r MP3, AAC |
| Optional cloud | Google Identity authorization + Drive REST v3 |

## 构建与快速开始

需要 **JDK 17** 和 **Android SDK 35**。本地调试构建不需要 Google 凭据或发布密钥库。

### Android Studio
1. 安装带有 Android SDK Platform 35 和 JDK 17 Gradle JVM 的 Android Studio。
2. 打开本仓库根目录，即包含 `settings.gradle.kts` 的目录。
3. 等待 Gradle 同步完成。Android Studio 会写入包含 `sdk.dir` 的 `local.properties`。
4. 在 API 26 或更高版本的设备或模拟器上运行 `app` 配置。

### 命令行
让 Gradle 指向 SDK，然后运行与 CI 相同的任务：

```bash
git clone https://github.com/homesweetlove/MusicCut.git
cd MusicCut
export ANDROID_HOME="$HOME/Android/Sdk"   # or set sdk.dir in local.properties
./gradlew :core:test :app:assembleDebug
```

调试 APK 会写入 `app/build/outputs/apk/debug/app-debug.apk`。

来自 [Android CI](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml) 的开发 APK 使用 `musiccut-debug-apk` 产物和临时调试签名。之后的调试构建可能需要先卸载先前的版本。请先备份项目。

签名发布的说明见 [docs/RELEASE.md](docs/RELEASE.md)。Google Drive 需要 Drive API，以及针对软件包 `com.musiccut.app` 和 **你自己的** 签名证书 SHA-1 的 Android OAuth 客户端。

## 项目结构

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

播放在专用的高优先级线程上混音。项目音频以 32-bit float WAV 存储，因此反复编辑仍保持无损。

## 许可证与第三方材料

MusicCut 源码采用 [Apache License 2.0](LICENSE) 许可。可选模型权重、商标和依赖许可证列于 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。请仅处理你有权编辑的音频。安全报告应提交到 [SECURITY.md](SECURITY.md)，不要发到公开 issue。
