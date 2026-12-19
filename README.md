# VeraxAI  — Universal Hybrid Audio Intelligence & On-Device Neural Synthesis Engine 🔊 🎶 

[![Platform](https://img.shields.io/badge/Platform-Web%20(Vercel)%20%7C%20Android%20(APK)%20%7C%20iOS%20(App%20Store)-0A0D14.svg?style=flat-square&logo=expo&logoColor=00F0FF)](https://expo.dev)
[![Framework](https://img.shields.io/badge/Framework-Expo%20SDK%2057%20%2B%20React%20Native%200.86.3-00F0FF.svg?style=flat-square&logo=react&logoColor=white)](https://reactnative.dev)
[![React](https://img.shields.io/badge/React-19.2.3-61DAFB.svg?style=flat-square&logo=react)](https://react.dev)
[![Package Manager](https://img.shields.io/badge/pnpm-9.x%2B-F69220.svg?style=flat-square&logo=pnpm&logoColor=white)](https://pnpm.io)
[![Local ASR](https://img.shields.io/badge/Local%20ASR-Whisper%20Large%20v3%20Turbo%20(GGML)-10B981.svg?style=flat-square&logo=openai)](https://github.com/ggerganov/whisper.cpp)
[![Local LLM](https://img.shields.io/badge/Local%20LLM-Google%20Gemma--4%20(E2B%20%7C%20E4B%20QAT%20%7C%20E4B%20Q4)-8A2BE2.svg?style=flat-square&logo=google)](https://ai.google.dev/gemma)
[![License](https://img.shields.io/badge/Weights%20License-Apache%202.0%20(Commercial%20Free)-3B82F6.svg?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)
[![Cloud Engine](https://img.shields.io/badge/Cloud%20Fallback-Deepgram%20Nova--3%20%7C%20Groq%20%7C%20Gemini%203.1-FF007F.svg?style=flat-square)](https://deepgram.com)
[![Graphics](https://img.shields.io/badge/Graphics-React%20Native%20Skia%20%2B%20Reanimated%204-FF3366.svg?style=flat-square)](https://shopify.github.io/react-native-skia/)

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

# VeraxAI

Cross-platform audio transcription, structured summarization, and local/cloud chat workspace built with Expo, React Native, Supabase, `llama.rn`, and `whisper.rn`.

- **Live Web App & Interactive Demo:** https://veraxai.vercel.app (click **Live Demo** or **Demo** to explore 3 seeded sessions and chat without signing in or touching a database)
- **Android APK Releases:** https://github.com/AlexBuildsLTS/VeraxAI-Release/releases
- **iOS (IPA):** Coming soon (TestFlight / App Store provisioning in progress)

---

## What It Does

- Transcribes YouTube links and uploaded audio/video files (`MP3`, `WAV`, `M4A`, `AAC`, `FLAC`, `OGG`, `MP4`) using direct ISO-639-1 caption extraction or speech-to-text.
- Produces structured JSON insights: summaries, timestamped chapters, key takeaways, conclusion, and SEO tags/keywords.
- Exports sessions to `.txt`, `.md`, `.srt`, `.vtt`, and `.json`.
- Runs a chat workspace with streaming Markdown rendering, system prompt presets, optional image analysis, and per-message engine badges (`On-Device`, `LAN Gateway`, or `Cloud`).
- Supports Bring Your Own Key (BYOK) for Gemini, Groq, Deepgram, and RapidAPI, stored with a 4-digit PIN lock and optional device biometrics.
- Ships an isolated, read-only Demo Mode on web and mobile with zero outbound Supabase requests.

---

## Screenshots

| View | Notes |
| :--- | :--- |
| **Landing Hero & Auth** | Two-stage scroll screen with the Obsidian Violet Acoustic Wavefield, Live Demo CTA, email/password auth, and Google OAuth account picker. |
| **Dashboard & History** | URL/file ingestion controls, language and difficulty selection, and session archive. |
| **Session Detail** | Verbatim transcript, timestamped chapters, takeaways, and multi-format export controls. |
| **Chat Sandbox & Models** | Streaming Markdown chat, on-device GGUF/GGML downloads, RAM/KV calibration, and `:4891` LAN server settings. |

<!--
Drop captured screenshots into docs/screenshots/ and uncomment to render them inline:
![Landing Hero](docs/screenshots/sign-in-hero.png)
![Dashboard](docs/screenshots/dashboard.png)
![Session Detail](docs/screenshots/session-detail.png)
![Chat Sandbox](docs/screenshots/chat-sandbox.png)
-->

---

## Hybrid Architecture

VeraxAI runs on-device inference, LAN-bridged phone inference, and cloud pipelines from a single codebase.

```mermaid
flowchart LR
    Client["Expo Client (Web / Android / iOS)"]
    Client -->|"On-device (native)"| LocalASR["whisper.rn (Q5_1 / Q8_0)"]
    LocalASR --> LocalLLM["llama.rn (Gemma-4 GGUF · Vulkan / Metal)"]
    Client -->|"Laptop over Wi-Fi"| LAN["Phone LAN Server (:4891)"]
    LAN --> LocalLLM
    Client -->|"Cloud pipeline"| Edge["Supabase Edge Function (process-video)"]
    Edge --> Captions["YouTube Captions (strict ISO-639-1)"]
    Edge --> STT["Deepgram Nova-3 / Groq Whisper-Large-v3-Turbo"]
    Edge --> Gemini["Gemini Cascade (3.5-flash-lite -> 3.5-flash -> 3.6-flash)"]
    Edge --> DB["Supabase Postgres (RLS + Realtime)"]
```

### 1. On-Device Engine (Android & iOS)

- **LLM (`llama.rn`, Vulkan on Android / Metal on iOS):**
  - `gemma-4-E2B-it-UD-Q4_K_XL` (~3.0 GB, 4 GB min RAM)
  - `gemma-4-E4B-it-qat-UD-Q2_K_XL` (~3.2 GB, 6 GB min RAM)
  - `gemma-4-E4B-it-Q4_K_M` (~4.6 GB, 6 GB min RAM)
- **Speech-to-Text (`whisper.rn`):**
  - `whisper-large-v3-turbo-q5_1` (~574 MB, 3 GB min RAM)
  - `whisper-large-v3-turbo-q8_0` (~874 MB, 4 GB min RAM)
- **RAM Calibration:** `store/useLocalAIStore.ts` subtracts OS overhead (LMKD/Jetsam) and active model weights (including Whisper co-load) to cap the KV-cache context window safely before calling `initLlama`.

### 2. Phone-to-Laptop LAN Inference Server (`:4891`)

When a `Gemma-4` model is loaded on Android/iOS, enabling **Models → Hardware → Local API Server → Allow LAN Exposure** binds `llama.rn`'s OpenAI-compatible HTTP endpoint to `0.0.0.0:4891` (with `expo-keep-awake` active).

1. Connect the phone and laptop to the same trusted Wi-Fi network.
2. Copy the phone's `http://<ip>:4891` endpoint from **Models → Hardware**.
3. On the laptop web app, paste it into **Web Gateway API** (or choose the **Phone (4891)** preset) and click **Ping Local Gateway**.
4. Open the **Chat Sandbox** — completions execute on the phone's hardware. Desktop runtimes (`LM Studio` on `:1234` and `Ollama` on `:11434`) use the same gateway field.

### 3. Cloud Pipeline (`supabase/functions/process-video`)

1. **Captions (`captions.ts`):** Normalizes the requested language to ISO-639-1 (`utils.ts`) and strictly matches `captionTracks`, preferring manual tracks over auto-generated `asr`. Never falls back to an unrelated language track.
2. **Audio STT (`deepgram.ts`, `groq.ts`):** When captions are unavailable or do not match the requested language, resolves audio and routes to **Deepgram Nova-3** (with optional speaker diarization) or **Groq `whisper-large-v3-turbo`** using the normalized ISO-639-1 code (or `detect_language=true` for `auto`).
3. **Structured Insights (`insights.ts`):** Generates deterministic JSON (`temperature: 0.0`) with an automatic model fallback cascade:
   1. `gemini-3.5-flash-lite`
   2. `gemini-3.5-flash`
   3. `gemini-3.6-flash`
4. **Auth & Persistence:** Supabase Postgres with Row-Level Security (RLS) on user tables, Realtime status updates, and Google OAuth configured with `prompt=select_account` on both web and native.

---

## Tech Stack

| Layer | Packages / Runtime |
| :--- | :--- |
| App & Routing | Expo `~57.0.34`, `expo-router` `~57.0.32`, React Native `0.86.3`, React `19.2.3`, TypeScript `6.0.3` |
| Styling & Motion | NativeWind `4.2.5`, Tailwind CSS `3.4.19`, Reanimated `4.5.1` |
| Background Rendering | `@shopify/react-native-skia` `2.6.2` (native SkSL shader); HTML5 `<canvas>` on web (no CanvasKit load) |
| State & Data | Zustand `4.5.7`, TanStack Query `5.90.21`, `@supabase/supabase-js` `^2.103.0` |
| On-Device Inference | `llama.rn` `^0.12.0-rc.9`, `whisper.rn` `^0.6.0` |
| Backend | Supabase Postgres + Deno `2.x` Edge Functions |
| Package Manager | `pnpm` `12.30.1` (Node `>= 20.0.0`) |

---

## Local Setup

### Prerequisites

- Node.js `>= 20.0.0`
- `pnpm` (`12.x`)
- Deno `2.x` (for Edge Function typecheck and lint)
- Android Studio / JDK (for local Android native builds)

### Environment Variables

Create `.env` in the repository root:

```env
EXPO_PUBLIC_SUPABASE_URL=https://your-project-ref.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key

# Optional overrides for local testing or vision chat fallback
EXPO_PUBLIC_GEMINI_API_KEY=
```

### Install & Run

```bash
pnpm install

# Start Metro dev server
pnpm start

# Platform shortcuts
pnpm web
pnpm android
pnpm ios
```

---

## Verification

```bash
# TypeScript check + ESLint
pnpm validate

# Production static web export (outputs to dist/)
pnpm build:web

# Supabase Edge Function check and lint
deno check --config supabase/functions/deno.json supabase/functions/process-video/index.ts
deno lint --config supabase/functions/deno.json supabase/functions/process-video
```

Deploy the Edge Function after modifying `supabase/functions/process-video/`:

```bash
pnpm functions:deploy process-video
```

---

## Android APK Builds (EAS)

The project uses EAS Build profiles defined in `eas.json` (`minSdkVersion: 26`, `largeHeap: true`):

```bash
# Standalone preview APK (local build)
eas build --platform android --profile preview --local

# Local release APK
eas build --platform android --profile localRelease --local

# Production Android App Bundle (Play Store)
eas build --platform android --profile production
```

Native **iOS IPA** builds are not yet published; TestFlight and App Store provisioning are in preparation.

---

## License

- Application source code: proprietary unless otherwise stated in the repository.
- On-device model weights (`Gemma-4`, `Whisper`) and native bindings (`llama.rn`, `whisper.rn`) remain subject to their respective upstream licenses.

