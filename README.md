# VeraxAI

[![Release](https://img.shields.io/github/v/release/AlexBuildsLTS/VeraxAI-Release?style=flat-square&logo=github&color=10B981&label=release)](https://github.com/AlexBuildsLTS/VeraxAI-Release/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20Android%20(APK)%20%7C%20iOS%20(Planned)-110F1D?style=flat-square&logo=expo&logoColor=A78BFA)](https://veraxai.vercel.app)
[![Framework](https://img.shields.io/badge/Expo%2057-React%20Native%200.86-7C3AED?style=flat-square&logo=react&logoColor=white)](https://reactnative.dev)
[![Local LLM](https://img.shields.io/badge/Local%20LLM-Gemma--4%20(E2B%20%7C%20E4B)-8B5CF6?style=flat-square&logo=google&logoColor=white)](https://ai.google.dev/gemma)
[![Local ASR](https://img.shields.io/badge/Local%20ASR-Whisper%20Large%20v3%20Turbo-10B981?style=flat-square&logo=openai&logoColor=white)](https://github.com/ggerganov/whisper.cpp)
[![Cloud](https://img.shields.io/badge/Cloud-Deepgram%20Nova--3%20%7C%20Groq%20%7C%20Gemini%203.5%2F3.6-475569?style=flat-square)](https://deepgram.com)

Cross-platform audio transcription, structured summarization, and chat workspace supporting both on-device (`llama.rn` / `whisper.rn`) and cloud inference.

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

> **Try without an account:** Open https://veraxai.vercel.app and click **Live Demo** to explore three sample sessions, transcripts, chapter timelines, engine logs, and interactive chat with no sign-up required.

### Install on Android

1. Open the [latest release](https://github.com/AlexBuildsLTS/VeraxAI-Release/releases/latest) on an Android device (Android 8.0 / API 26 or newer).
2. Download the attached `.apk` file.
3. Open it and allow installation from your browser or file manager if prompted.
4. Launch **VeraxAI**, sign in (or choose **Live Demo**), and optionally download on-device models under **Models**.

---

## What It Does

- **Transcription & structured notes:** Turns YouTube links and uploaded audio/video files (`MP3`, `WAV`, `M4A`, `AAC`, `FLAC`, `OGG`, `MP4`) into verbatim transcripts, summaries, timestamped chapters, key takeaways, and SEO tags.
- **Multi-format exports:** Exports sessions to `.txt`, `.md`, `.srt`, `.vtt`, and `.json`.
- **Streaming Markdown chat:** Native React Native chat renderer (no WebView) with headings, lists, links, blockquotes, inline code, scrollable code blocks with copy, saved system prompts, optional image analysis, and per-message engine labels (`On-Device`, `LAN Gateway`, or `Cloud`).
- **Bring Your Own Key (BYOK):** Optional personal API keys for Gemini, Groq, Deepgram, and RapidAPI, protected by a 4-digit PIN lock and optional device biometrics.
- **No-login demo mode:** Runs strictly in memory with zero database writes so anyone can evaluate the workspace before creating an account.

---

## Hybrid Architecture

VeraxAI supports on-device inference, LAN-bridged phone inference, and cloud processing from a single codebase.

```mermaid
flowchart LR
    Client["VeraxAI Client (Web / Android / iOS)"]
    Client -->|"On-device (native)"| LocalASR["whisper.rn (Q5_1 / Q8_0)"]
    LocalASR --> LocalLLM["llama.rn (Gemma-4 GGUF · Vulkan / Metal)"]
    Client -->|"Laptop over Wi-Fi"| LAN["Phone LAN Server (:4891)"]
    LAN --> LocalLLM
    Client -->|"Cloud pipeline"| Edge["Supabase Edge Function"]
    Edge --> Captions["YouTube Captions (ISO-639-1 matched)"]
    Edge --> STT["Deepgram Nova-3 / Groq Whisper"]
    Edge --> Gemini["Gemini Cascade (3.5-flash-lite -> 3.5-flash -> 3.6-flash)"]
    Edge --> DB["Supabase Postgres (RLS + Realtime)"]
```

### 1. On-Device Engine (Android & iOS)

Models run locally in device memory with automatic RAM and KV-cache calibration based on available OS headroom and active model co-loading:

| Configuration | Download Size | Minimum RAM |
| :--- | :---: | :---: |
| Cloud mode only | App binary only | Any Android 8.0+ |
| Whisper Large v3 Turbo (`Q5_1`) | ~574 MB | 3 GB (4–6 GB alongside Gemma-4) |
| Whisper Large v3 Turbo (`Q8_0`) | ~874 MB | 4 GB (8–12 GB alongside Gemma-4) |
| Gemma-4 E2B (`Q4_K_XL`) | ~3.0 GB | 4 GB (6 GB recommended) |
| Gemma-4 E4B QAT (`UD-Q2_K_XL`) | ~3.2 GB | 6 GB (8 GB recommended) |
| Gemma-4 E4B (`Q4_K_M`) | ~4.6 GB | 6 GB (8 GB recommended) |

### 2. Phone-to-Laptop LAN Server (`:4891`)

When a Gemma-4 model is loaded on Android, enabling **Models → Hardware → Local API Server → Allow LAN Exposure** binds an OpenAI-compatible HTTP endpoint to `0.0.0.0:4891` on your local Wi-Fi network:

1. Connect the phone and laptop to the same trusted Wi-Fi network.
2. Copy the `http://<ip>:4891` endpoint from **Models → Hardware** on your phone.
3. On the laptop web app, paste it into **Web Gateway API** (or pick the **Phone (4891)** preset) and click **Ping Local Gateway**.
4. Open the **Chat Sandbox** — completions run directly on your phone's hardware. Local desktop runtimes (`LM Studio` on `:1234` and `Ollama` on `:11434`) use the same gateway field.

### 3. Cloud Pipeline

- **Captions:** Normalizes the requested language to ISO-639-1 and strictly matches available tracks, preferring manual captions over auto-generated (`asr`) tracks.
- **Speech-to-text fallback:** When captions are unavailable or do not match the requested language, routes audio to **Deepgram Nova-3** (with optional speaker diarization) or **Groq Whisper-Large-v3-Turbo** with the normalized ISO-639-1 language code.
- **Structured insights:** Deterministic JSON synthesis (`temperature: 0.0`) with an automatic fallback cascade across `gemini-3.5-flash-lite`, `gemini-3.5-flash`, and `gemini-3.6-flash`.
- **Auth & persistence:** Supabase Postgres with Row-Level Security (RLS), Realtime status updates, Google OAuth with account selection, and self-service account deletion.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| App & Routing | Expo 57, Expo Router, React Native 0.86, React 19, TypeScript |
| Styling & Rendering | NativeWind, Reanimated 4, React Native Skia (native), HTML5 Canvas (web) |
| State & Data | Zustand, TanStack Query, Supabase JS |
| On-Device Inference | `llama.rn` (Vulkan / Metal), `whisper.rn` |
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
| **Landing & Auth** | Overview, one-click Live Demo, email/password auth, Google account picker, and in-app Terms & Privacy. |
| **Dashboard & History** | URL and file submission, language/depth options, and searchable session archive. |
| **Session Detail** | Verbatim transcript, timestamped chapters, key takeaways, and multi-format export controls. |
| **Chat & Models** | Streaming Markdown chat, on-device model downloads, RAM calibration, engine logs, and `:4891` LAN server controls. |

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

<sub>© 2026 VeraxAI (`v1.1.0` · `Build 2`). All rights reserved. Made in Sweden 🇸🇪 · Terms & Privacy available in-app · Account deletion via Settings → Security</sub>

</div>
