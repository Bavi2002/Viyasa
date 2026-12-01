# Viyasa — On-Device AI Writing Assistant

[![Latest Release](https://img.shields.io/github/v/release/Bavi2002/Viyasa?style=flat&color=3399FF&label=Download)](https://github.com/Bavi2002/Viyasa/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android_14%2F15-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Runtime](https://img.shields.io/badge/Runtime-Google_LiteRT--LM-blue?logo=google)](https://ai.google.dev/edge/litert)
[![Privacy](https://img.shields.io/badge/Privacy-100%25_Offline-000000)](https://github.com/Bavi2002/Viyasa)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Support on Ko-fi](https://img.shields.io/badge/Support_on-Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/I7H42B846I)

**Viyasa** is a modern, high-performance, strictly offline AI writing and language assistant for Android. Powered by Google's **LiteRT-LM** (formerly TensorFlow Lite GenAI / MediaPipe GenAI), Viyasa runs state-of-the-art quantized language models directly on your smartphone with zero cloud dependencies, complete privacy, and zero subscription fees.

---

## 📥 1-Click Download (GitHub Release)

[![Download Viyasa APK](https://img.shields.io/badge/Download_APK-Viyasa_(Latest)-000000?style=for-the-badge&logo=android&logoColor=3DDC84)](https://github.com/Bavi2002/Viyasa/releases/latest/download/Viyasa-arm64.apk)

| Package Variant | Size | Best For | 1-Click Direct Download |
|---|---|---|---|
| **ARM64-v8a** | ~34 MB | **Recommended** for almost all modern Android phones | [⚡ **Download Viyasa-arm64.apk**](https://github.com/Bavi2002/Viyasa/releases/latest/download/Viyasa-arm64.apk) |
| **Universal** | ~59 MB | Compatible with all device architectures & emulators | [📦 **Download Viyasa-universal.apk**](https://github.com/Bavi2002/Viyasa/releases/latest/download/Viyasa-universal.apk) |

> Always points to the newest build automatically via **[GitHub Releases](https://github.com/Bavi2002/Viyasa/releases/latest)**.

---

## ✨ Key Features

### 1. Instant System Text Replacement (`Rewrite`)
- Highlight any text in **WhatsApp**, **Gmail**, **Chrome**, **Slack**, or any Android text field.
- Tap **Rewrite** in the system text context menu to fix grammar, verb tenses, and typos **in-place in under 2 seconds** with zero app-switching.

### 2. Viyasa Floating Tool Dock (`Viyasa`)
- Tap **Viyasa** in the text selection menu to open an overlay tool dock without leaving your current app:
  - **Rewrite**: Adjust phrasing tone (*Natural*, *Casual*, *Professional*, or *Custom instructions*).
  - **Translate**: Translate between 9 languages (*English, Spanish, French, German, Italian, Portuguese, Arabic, Japanese, Chinese*) completely offline.
  - **Summarize**: Condense text into concise bullet points or a single executive takeaway.
  - **Continue Writing**: Natural co-writer continuation in the same voice and style.

### 3. Integrated AI Playground & Hardware Monitor
- Test, experiment, and benchmark prompt transformations with live latency and memory usage reporting.
- Real-time device hardware inspection (CPU cores, RAM capacity, OpenCL GPU support).

---

## 🧠 Supported AI Models

| Model | Size | Hardware Target | Specialization |
|---|---|---|---|
| **Gemma 3 (270M-IT)** | 272 MB | Any phone ($\ge$ 2 GB RAM) | Google's ultra-compact edge model. Optimized for multi-core CPU (XNNPack) for ~1.5s lightning inference. |
| **Qwen3 (0.6B Q4)** | 343 MB | Modern phones ($\ge$ 4 GB RAM) | Recommended for high multilingual accuracy across 30+ languages. |

> **Custom Sideloading**: Import any custom `.litertlm` model file directly from device storage via the built-in file picker.

---

## 🛠️ Architecture & Tech Stack

- **UI & Architecture**: Modern Jetpack Compose, Kotlin Coroutines, StateFlow, MVVM architecture.
- **Theme**: Material 3 Expressive with strict monochrome black & white contrast.
- **Inference Runtime**: Google LiteRT-LM Android API (`com.google.ai.edge.litertlm:litertlm-android`).
- **Storage & State**: AndroidX DataStore Preferences.
- **Integration**: Android 14/15 `ACTION_PROCESS_TEXT` system contract.

---

## 💻 Building from Source

### Prerequisites
- Android Studio Ladybug (2024.2+) or newer
- JDK 17
- Android SDK 35 (Android 15)
- Physical Android device (arm64-v8a) with Developer Options & USB Debugging enabled

```bash
# Clone the repository
git clone https://github.com/Bavi2002/Viyasa.git
cd Viyasa

# Build release APKs
./gradlew assembleRelease

# Generated APKs will be located at:
# app/build/outputs/apk/release/
```

---

## ☕ Support

If you enjoy using Viyasa and find it useful, consider supporting development:

[![Support on Ko-fi](https://img.shields.io/badge/Support_on-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/I7H42B846I)

---

## 📄 License

This project is open-source under the [Apache License 2.0](LICENSE).
