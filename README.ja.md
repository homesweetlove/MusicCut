<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <strong>日本語</strong> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

# MusicCut

**録音、Kotlin DSPミキシング、任意のオンデバイス・ステム分離のためのオープンソース Android マルチトラックエディタ。**

[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Audio DSP](https://img.shields.io/badge/Audio-DSP-orange)](core/src/main/kotlin/com/musiccut/core/dsp)
[![CI](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml/badge.svg)](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

[Releases](https://github.com/homesweetlove/MusicCut/releases) · [CI](https://github.com/homesweetlove/MusicCut/actions)

</div>

MusicCut は開発プレビューです。コアテストとデバッグ APK のビルドは GitHub Actions で実行されます。実機での録音、モデルのダウンロード、Google Drive のサインインには、引き続き端末側の設定が必要です。署名済みリリース APK は、非公開のキーストアが設定された後にのみ提供されます。[docs/RELEASE.md](docs/RELEASE.md) を参照してください。

MusicCut は Apple、Logic Pro、および任意の分離モデルの作者とは独立しています。製品名は互換性または着想の説明にのみ使用します。

## オーディオパイプライン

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

インポート、Logic の `.logicx` ZIP パッケージ、メディアブラウザ、またはマイクのテイクがタイムラインに載ります。分離は任意で、ドライなリージョン音声に対して実行され、新しいトラックを書き出します。再生とバウンスは、トラックインサート、センド、Aux バス、マスターチェーンを通して 32-bit float でミックスします。

## 機能

### マルチトラック編集と録音
- 小節/拍ルーラー、ピンチズーム、スナップ、マーカー、サイクル再生を備えた波形タイムライン
- 非破壊の分割、カット、コピー、貼り付け、挿入、リップル削除、結合、フェード、リバース、ノーマライズ、取り消し/やり直し
- すべてのトラックとマーカーをまとめて移動するアレンジメントセクション
- メトロノーム、1小節のカウントイン、オーバーダブのテイクフォルダ、テイク/範囲コンピングを備えたマイク録音

### DSP エフェクトとミキシング
- トラック、Aux バス、Stereo Out 上の 41 個の内蔵インサートプラグイン。並べ替え、バイパス、プリセットに対応
- EQ、ダイナミクス、リバーブ、ディレイ、モジュレーション、ディストーション、フィルター、ピッチ、イメージング、ユーティリティ処理
- サイドチェーンキー、サミングスタック、グループ、Pre/Post Aux センド、Latch 書き込み付きオートメーション
- Flex Time / Flex Pitch、テンポ検出、-14 / -16 / -9 LUFS の LUFS 書き出しターゲット

### 任意のオンデバイス・ステム分離
モデルは要求時にダウンロードされ、リポジトリや APK には同梱されません。

| エンジン | 結果 |
| --- | --- |
| UVR MDX-Net Voc FT | ONNX Runtime によるボーカル / インストゥルメンタル (~64 MB) |
| Kim Vocal 2 | 同じ MDX-Net パイプライン、別のボーカルモデル |
| HT-Demucs 6-stem | ボーカル、ドラム、ベース、ギター、ピアノ、その他 (~136 MB) |
| Fast spectral DSP | ステレオセンターのボーカル / インストゥルメンタル分割、モデルのダウンロードなし |

### ファイルと共有
- WAV 16/24/32-float、MP3 320/192 kbps、または M4A AAC で書き出し。ローカル保存または共有
- 約 1 分ごとに自動保存し、起動時に最後のプロジェクトを再度開く
- パッケージの ZIP からの Logic Pro `.logicx` のベストエフォートなインポート
- 対応する Android OAuth クライアントを作成した後、`drive.file` スコープでの任意の Google Drive アップロード

## 技術スタック

| 層 | 選択 |
| --- | --- |
| Language | Kotlin 2.0.21, JVM 17 |
| UI | Jetpack Compose, Material 3 |
| Android | minSdk 26, compileSdk / targetSdk 35, AGP 8.7.3, Gradle 8.11.1 |
| Audio I/O | `AudioRecord`, `AudioTrack`, MediaCodec decode, AAC encode |
| DSP core | Pure Kotlin FFT, biquad/SVF, delay, convolution, loudness, time/pitch |
| Separation | ONNX Runtime 1.20.0 for MDX-Net and HT-Demucs |
| Export | 32-bit float WAV project storage, jump3r MP3, AAC |
| Optional cloud | Google Identity authorization + Drive REST v3 |

## ビルドとクイックスタート

**JDK 17** と **Android SDK 35** が必要です。ローカルのデバッグビルドには Google の認証情報やリリース用キーストアは不要です。

### Android Studio
1. Android SDK Platform 35 と JDK 17 の Gradle JVM を備えた Android Studio をインストールします。
2. `settings.gradle.kts` を含むこのリポジトリのルートを開きます。
3. Gradle の同期が終わるまで待ちます。Android Studio が `sdk.dir` を含む `local.properties` を書き出します。
4. API 26 以降の端末またはエミュレータで `app` 構成を実行します。

### コマンドライン
Gradle に SDK を指定し、CI と同じタスクを実行します。

```bash
git clone https://github.com/homesweetlove/MusicCut.git
cd MusicCut
export ANDROID_HOME="$HOME/Android/Sdk"   # or set sdk.dir in local.properties
./gradlew :core:test :app:assembleDebug
```

デバッグ APK は `app/build/outputs/apk/debug/app-debug.apk` に書き出されます。

[Android CI](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml) の開発用 APK は `musiccut-debug-apk` アーティファクトと一時的なデバッグ署名を使用します。後のデバッグビルドでは、以前のビルドのアンインストールが必要になる場合があります。先にプロジェクトをバックアップしてください。

署名済みリリースは [docs/RELEASE.md](docs/RELEASE.md) に記載されています。Google Drive には Drive API に加え、パッケージ `com.musiccut.app` と **ご自身の** 署名証明書 SHA-1 用の Android OAuth クライアントが必要です。

## プロジェクト構成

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

再生は専用の高優先度スレッドでミックスします。プロジェクト音声は 32-bit float WAV として保存されるため、編集を繰り返してもロスレスのままです。

## ライセンスとサードパーティ資料

MusicCut のソースは [Apache License 2.0](LICENSE) の下でライセンスされています。任意のモデル重み、商標、依存関係のライセンスは [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) に記載されています。編集する権限のある音声のみを処理してください。セキュリティ報告は公開 issue ではなく [SECURITY.md](SECURITY.md) に送ってください。
