# VeraxAI

[![Release](https://img.shields.io/github/v/release/AlexBuildsLTS/VeraxAI-Release?style=flat-square&logo=github&color=10B981&label=release)](https://github.com/AlexBuildsLTS/VeraxAI-Release/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20Android%20(APK)%20%7C%20iOS%20(Planned)-110F1D?style=flat-square&logo=expo&logoColor=A78BFA)](https://veraxai.vercel.app)
[![Framework](https://img.shields.io/badge/Expo%2057-React%20Native%200.86-7C3AED?style=flat-square&logo=react&logoColor=white)](https://reactnative.dev)
[![Local LLM](https://img.shields.io/badge/Local%20LLM-Gemma--4%20(E2B%20%7C%20E4B)-8B5CF6?style=flat-square&logo=google&logoColor=white)](https://ai.google.dev/gemma)
[![Local ASR](https://img.shields.io/badge/Local%20ASR-Native%20WAV%20Extractor%20%2B%20Whisper%20v3%20Turbo-10B981?style=flat-square&logo=openai&logoColor=white)](https://github.com/ggerganov/whisper.cpp)
[![Cloud](https://img.shields.io/badge/Cloud-Deepgram%20Nova--3%20%7C%20Groq%20%7C%20Gemini%203.8%2F3.6%2F3.5-475569?style=flat-square)](https://deepgram.com)

Cross-platform audio transcription, structured summarization, and chat workspace supporting both on-device (`verax-audio-extractor` / `whisper.rn` / `llama.rn`) and cloud inference.

> **Source code:** Kept in a private repository. This repository hosts official releases, release notes, and issue tracking. A live walkthrough of the codebase is available upon request during interviews.

---

## Download & Install

<div align="center">

| Platform | Status | Get It |
| :--- | :---: | :---: |
| **Android (APK)** | [![Latest Release](https://img.shields.io/github/v/release/AlexBuildsLTS/VeraxAI-Release?style=flat-square&logo=android&logoColor=white&label=latest&color=10B981)](https://github.com/AlexBuildsLTS/VeraxAI-Release/releases/latest) | **[Download APK →](https://github.com/AlexBuildsLTS/VeraxAI-Release/releases/latest)** |
| **Web App** | [![Web App](https://img.shields.io/badge/live-demo_ready-7C3AED?style=flat-square&logo=vercel&logoColor=white)](https://veraxai.vercel.app) | **[Open Web App →](https://veraxai.vercel.app)** |
| **Google Play Store** | ![Google Play](https://img.shields.io/badge/status-in_preparation-D97706?style=flat-square&logo=googleplay&logoColor=white) | Coming soon |
| **iOS (App Store / IPA)** | ![iOS](https://img.shields.io/badge/status-planned-475569?style=flat-square&logo=apple&logoColor=white) | TestFlight planned |

</div>

> **Try it live without an account:** Open https://veraxai.vercel.app and click **Live Demo** to run live guest transcriptions (up to 500 MB / 2 cloud runs per 24h via anonymous Supabase sessions) or explore three pre-processed sessions, transcripts, chapters, architecture simulator, and interactive chat immediately.

### Install on Android

1. Open the [latest release](https://github.com/AlexBuildsLTS/VeraxAI-Release/releases/latest) on an Android device (Android 8.0 / API 26 through Android 17 / API 37).
2. Download the attached `VeraxAI-v1.3.0.apk` file.
3. Open it and allow installation from your browser or file manager if prompted.
4. Launch **VeraxAI**, sign in (or choose **Live Demo**), and optionally download on-device models under **Models**.

---

## What It Does

- **Multi-format transcription & structured notes:** Turns YouTube links and uploaded audio (`MP3`, `WAV`, `M4A`, `AAC`, `FLAC`, `OGG`, `OPUS`, `WEBM`) or video (`MP4`, `MOV`, `MKV`, `AVI`, `M4V`, `3GP`) files into verbatim transcripts, summaries, timestamped chapters, key takeaways, and SEO tags—offline on Android/iOS or in the cloud up to 500 MB.
- **Truthful engine & confidence telemetry:** Persists exact extraction providers (`Deepgram Nova-3`, `Groq Whisper v3 Turbo`, `YouTube Captions`, `Gemini Native Audio`, `On-Device Whisper`) and displays calibrated ASR confidence percentages only when measured, switching to truthful Source Type labels when a path does not emit probabilities.
- **Multi-format exports:** Exports sessions to `.txt`, `.md`, `.srt`, `.vtt`, and `.json`.
- **Streaming Markdown chat & optional saved threads:** Native React Native chat renderer (no WebView) with headings, lists, links, blockquotes, inline code, scrollable code blocks with copy, saved system prompts, optional local-only saved chat threads (up to 25 threads on-device, zero cloud writes), optional image analysis, and per-message engine labels (`On-Device`, `LAN Gateway`, or `Cloud`).
- **Zero-app Wi-Fi LAN chat (`:4891`):** Turn a phone running Gemma-4 into an embedded HTTP/1.1 OpenAI-compatible LAN server with a built-in browser chat UI accessible from Safari or Chrome on any device on the same Wi-Fi.
- **Bring Your Own Key (BYOK):** Optional personal API keys for Gemini, Groq, Deepgram, and RapidAPI, protected by a 4-digit PIN lock and optional device biometrics.
- **Live working demo & architecture simulator:** Evaluate live guest transcription, three showcase sessions, and an interactive pipeline routing simulator directly from the landing page without creating an account.

---

## Hybrid Architecture

VeraxAI supports native on-device extraction and inference, LAN-bridged phone inference, and hardened cloud failover from a single codebase.

```mermaid
flowchart LR
    Client["VeraxAI Client (Web / Android / iOS)"]
    Client -->|"On-device media (APK/iOS)"| Extractor["verax-audio-extractor (Kotlin MediaCodec / Swift AVAssetReader -> 16 kHz WAV)"]
    Extractor --> LocalASR["whisper.rn (Q5_1 / Q8_0)"]
    LocalASR --> LocalLLM["llama.rn (Gemma-4 GGUF · Vulkan / Metal)"]
    Browser["Any Wi-Fi Browser / OpenAI Client"] -->|"HTTP/1.1 + SSE (:4891)"| LAN["Embedded Phone LAN Server (react-native-tcp-socket)"]
    LAN --> LocalLLM
    Client -->|"Cloud pipeline (<= 500 MB signed URL)"| Edge["Supabase Edge Function (125s deadline · 50+ key pool)"]
    Edge --> Captions["YouTube Captions (ISO-639-1 matched)"]
    Edge --> STT["Deepgram Nova-3 / Groq Whisper v3 Turbo"]
    Edge --> Gemini["Gemini Cascade (3.8-flash -> 3.6-flash -> 3.5-flash-lite -> 3.5-flash)"]
    Edge --> DB["Supabase Postgres (RLS + Realtime)"]
```

### 1. On-Device Engine (Android & iOS)

VeraxAI ships a custom local Expo Module (`verax-audio-extractor`) written in Kotlin (`MediaExtractor` + `MediaCodec` + phase-continuous resampling) and Swift (`AVAssetReader` + `AVAssetReaderAudioMixOutput`) that converts `.mp4`, `.m4a`, `.mp3`, `.aac`, `.mov`, `.mkv`, `.ogg`, `.flac`, and `.webm` files locally into 16 kHz mono 16-bit PCM `.wav` for offline `whisper.rn` transcription, while keeping a zero-copy fast path for existing `.wav` recordings (`100–200 MB+` supported) and cleaning up temporary buffers automatically.

`llama.rn` runs Gemma-4 GGUF models with continuous physics-driven RAM and KV-cache calibration (`q8_0` / `q4_0` / `f16`, scaling from 4 GB phones up to `128,000` context tokens on 16–24 GB hardware), bi-directional coupled `Prefill` / `Max Decode` controls with direct numeric input, hierarchical Map-Reduce chunked synthesis for multi-hour recordings, sequential Gemma/Whisper RAM handoff on large files, live `whisper.rn` progress + `llama.rn` prefill/decode `tok/s` telemetry, and cold-boot RAM reconciliation.

| Configuration | Download Size | Minimum RAM |
| :--- | :---: | :---: |
| Cloud mode only | App binary only | Any Android 8.0+ |
| Whisper Large v3 Turbo (`Q5_1`) | ~574 MB | 3 GB (4–6 GB alongside Gemma-4) |
| Whisper Large v3 Turbo (`Q8_0`) | ~874 MB | 4 GB (8–12 GB alongside Gemma-4) |
| Gemma-4 E2B (`Q4_K_XL`) | ~3.0 GB | 4 GB (6 GB recommended) |
| Gemma-4 E4B QAT (`UD-Q2_K_XL`) | ~3.2 GB | 6 GB (8 GB recommended) |
| Gemma-4 E4B (`Q4_K_M`) | ~4.6 GB | 6 GB (8 GB recommended) |

### 2. Embedded Native HTTP/1.1 LAN Server & Zero-App Browser Chat (`:4891`)

When a Gemma-4 model is loaded on Android or iOS, enabling **Models → Hardware → Local API Server → Allow LAN Exposure** starts a native TCP HTTP/1.1 server (`react-native-tcp-socket`) bound to `0.0.0.0:4891` (with serialized lifecycle management, automatic 10-port failover if `:4891` is occupied, single-flight C++ mutex protection, mid-stream abort cancellation, and byte-accurate UTF-8 / chunked SSE framing):

- **Zero-app Wi-Fi browser chat (`GET /`):** Open `http://<phone-ip>:4891` directly in Safari or Chrome on any phone or laptop on the same Wi-Fi to use the built-in Obsidian Violet streaming Markdown chat interface—same-origin over HTTP with zero app install, zero Mixed Content blocks, and zero CORS issues.
- **OpenAI-compatible API & VeraxAI gateway:** Exposes `GET /health`, `GET /v1/models`, and `POST /v1/chat/completions` (`stream: true` chunked SSE and `stream: false` JSON) for another VeraxAI client, `curl`, or any OpenAI-compatible tool. Local desktop runtimes (`LM Studio` on `:1234` and `Ollama` on `:11434`) use the same Web Gateway field.

### 3. Cloud Pipeline

- **Anti-504 deadline & 50+ provider key pool:** Enforces a strict 125-second wall-clock budget below Supabase's 150-second gateway limit with per-key 429 cooldowns across `BYOK`, environment keys, and database fallback keys for Gemini, Deepgram, Groq, and RapidAPI.
- **Captions & audio rescue:** Uses direct residential-IP YouTube caption extraction on native builds, normalizes the requested language to ISO-639-1 across watch-page, Innertube, and RapidAPI lookups (preferring manual captions over auto-generated tracks), and falls back to direct Gemini native YouTube transcription when proxy hosts fail.
- **Speech-to-text & 500 MB streaming uploads:** Routes audio to **Deepgram Nova-3** (with optional speaker diarization and utterance confidence) or **Groq Whisper-Large-v3-Turbo** (`verbose_json` segment confidence). Cloud uploads support up to 500 MB per file across both signed-in accounts and Live Demo, streaming files above 24 MB straight from Supabase Storage to Deepgram Nova-3 via signed URL with zero Edge Function RAM buffering.
- **Structured insights & auth:** Deterministic JSON synthesis (`temperature: 0.0`) across `gemini-3.8-flash` → `gemini-3.6-flash` → `gemini-3.5-flash-lite` → `gemini-3.5-flash`, backed by Supabase Postgres Row-Level Security (RLS), Realtime updates, anonymous Live Demo guest sessions, Google OAuth with account selection, and self-service account deletion.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| App & Routing | Expo 57, Expo Router, React Native 0.86, React 19, TypeScript |
| Styling & Rendering | NativeWind, Reanimated 4, React Native Skia (native), HTML5 Canvas (web) |
| State & Data | Zustand, TanStack Query, Supabase JS |
| Native Media Extraction | `verax-audio-extractor` (Kotlin `MediaCodec` / Swift `AVAssetReader` → 16 kHz PCM WAV) |
| On-Device Inference | `llama.rn` (Vulkan / Metal), `whisper.rn` |
| Local Networking | `react-native-tcp-socket` (embedded HTTP/1.1 + SSE LAN server) |
| Backend | Supabase Postgres (RLS), Deno Edge Functions |

---

## Screenshots

<!--
Add screenshots to assets/screenshots/ (or docs/screenshots/) and uncomment:
![Landing Hero](docs/screenshots/sign-in-hero.png)
![Dashboard](docs/screenshots/dashboard.png)
![Session Detail](docs/screenshots/session-detail.png)
![Chat Sandbox](docs/screenshots/chat-sandbox.png)
-->

| View | Summary |
| :--- | :--- |
| **Landing, Auth & Architecture** | Overview, one-click Live Demo, email/password auth, Google account picker, in-app Terms & Privacy, and Stage 3 interactive pipeline simulator. |
| **Dashboard & History** | URL and file submission (up to 500 MB cloud / offline multi-format native), language/depth options, and searchable session archive. |
| **Session Detail** | Verbatim transcript, exact engine & measured confidence/source-type telemetry, timestamped chapters, key takeaways, and multi-format export controls. |
| **Chat & Models** | Streaming Markdown chat with opt-in local saved threads, on-device model downloads, continuous RAM calibration, engine `tok/s` logs, and `:4891` LAN server + browser chat controls. |

---

## Support & Feedback

Found a bug or have a feature request?

- **Report a bug** → [Open an issue](https://github.com/AlexBuildsLTS/VeraxAI-Release/issues/new) (include the release version, device model, OS version, RAM, and steps to reproduce; for local-model issues, attach logs from **Models → LLM Logs**)
- **Suggest a feature** → [Open an issue](https://github.com/AlexBuildsLTS/VeraxAI-Release/issues/new)
- **Follow releases** → Star the repository to stay updated on new builds

---

## License

- **VeraxAI application:** All rights reserved. Application source code is proprietary and closed-source.
- **Gemma-4 model weights:** Released under the [Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0) (free to download, modify, self-host, and use commercially).
- **Whisper & native runtimes:** Optional Whisper model weights and the `llama.rn` / `whisper.rn` bindings are licensed under their respective open-source licenses (including MIT).

---

<div align="center">

<!-- Upload assets/icon.png to VeraxAI-Release and uncomment the line below: -->
<!-- <img src="https://raw.githubusercontent.com/AlexBuildsLTS/VeraxAI-Release/main/assets/icon.png" width="48" alt="VeraxAI" /> -->

**VeraxAI** — Audio to transcripts, structured notes, and chat, on-device or in the cloud.

<sub>© 2026 VeraxAI (`v1.3.0`). All rights reserved. Made in Sweden 🇸🇪 · Terms & Privacy available in-app · Account deletion via Settings → Security</sub>

</div>
