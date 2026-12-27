# Friday (`com.alam.friday`)

**Friday** is Alam's customized, open-source (**GPL-3.0-or-later**) Android ARM64 personal AI agent — forked from [`nano-muse/nanoMuse`](https://github.com/nano-muse/nanoMuse) (`v1.0.12 Anchor` / OpenMinis `1.13`) and rebranded with independent package identity, updater, Hindi/Hinglish safety rules, and **33 BYOK providers** (including **Meta Model API `muse-spark-1.3`**).

<p>
  <a href="https://github.com/Vrbx84/nanoMuse-byok/releases/latest"><img src="https://img.shields.io/github/v/release/Vrbx84/nanoMuse-byok?label=latest%20release&color=0a66e4" alt="Latest Release"></a>
  <a href="https://github.com/Vrbx84/nanoMuse-byok/actions/workflows/android.yml"><img src="https://github.com/Vrbx84/nanoMuse-byok/actions/workflows/android.yml/badge.svg?branch=main" alt="Android Build"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Vrbx84/nanoMuse-byok?label=license" alt="GPL-3.0-or-later"></a>
</p>

## Download

- **Latest Android APK (ARM64, Android 8.0+):** [Releases](https://github.com/Vrbx84/nanoMuse-byok/releases/latest)
- **Package ID:** `com.alam.friday` *(installs cleanly side-by-side with official `nanoMuse`, `com.alam.muse`, and `com.alam.antigravity`!)*
- **Updater Source:** `Vrbx84/nanoMuse-byok` GitHub Releases *(upstream `nanomuse.cn` update index disabled)*

## What's Customized in Friday

| Area | Upstream `nanoMuse` | **Friday (`com.alam.friday`)** |
| :--- | :--- | :--- |
| **App Name & Package ID** | `nanoMuse` (`io.github.nanomuse.app`) | **`Friday` (`com.alam.friday`)** |
| **Versioning & Updater** | `1.0.12 (59)` → `nanomuse.cn` / `nano-muse/nanoMuse` | **Dynamic `1.0.1-r<N>`** → **`Vrbx84/nanoMuse-byok` Releases** |
| **Default Agent Soul** | `nanoMuse` (English) | **`Friday`** + concise bilingual **Hinglish / Hindi / English** rule |
| **About / Issues / Privacy Links** | `nano-muse/nanoMuse` | **`Vrbx84/nanoMuse-byok`** *(with GPL-3.0 upstream credit)* |
| **Hands & Browser `TapWords`** | Chinese + English | **Chinese + English + Hindi/Devanagari** (`भुगतान`, `पेमेंट`, `ट्रांसफर`, `हटाएं`, `डिलीट`, `भेजें`, `ओटीपी`, `पासवर्ड`, `कैप्चा`) |
| **BYOK Provider Catalogue** | 32 providers | **33 providers** — adds **Meta Model API (`muse-spark-1.3`)** natively in both Android `assets/nanomuse/providers.json` and `nanomuse/llm/providers.json` |
| **GitHub Actions CI** | Artifact-only debug APK (14-day retention) | **Direct GitHub Release APK Publisher** (`Friday-v1.0.1-r<N>-arm64.apk`) |

## Core Capabilities (Full Native Engine, ~69 MB APK)

- **On-Device Linux Sandbox:** Embedded **PRoot** (`NDK r27c`) + **Alpine Linux** rootfs + **`rclone.aar`** (`Go 1.26`).
- **Hands Virtual Display:** Background GUI operator powered by Shizuku / Wireless Debugging with live PiP preview, takeover for logins/CAPTCHAs, and step replay.
- **Browser Automation:** Native headless/WebView browser tool with element guards.
- **Sentinel 6-Step Safety Gate:** Risk tiers, per-conversation taint tracking, scoped grants (`Once` / `This Chat` / `24h` / `Always`), encrypted credential vault, environment scrubbing, and JSONL audit log.
- **Multi-Device Hub & Sync:** `@Device` task delegation across Android, Desktop (`harness/dsh-nanomuse/`), Web Console (`web/`), and self-hosted Cloud Relay (`cloud/`).
- **BYOK + OAuth:** **33 API-key providers** (OpenRouter, OpenAI, **Meta Model API `muse-spark-1.3`**, Google Gemini, Anthropic Claude, DeepSeek, Groq, xAI Grok, Mistral, Kimi/Moonshot, Bailian, Zhipu GLM, SiliconFlow, MiniMax, Hopscotch, Ollama, LM Studio, vLLM, Custom) **+** **ChatGPT / Claude / Gemini / Kimi / OpenRouter** account sign-in.
- **Companion Rooms:** Animated Dragon Avatar, Chat, Feed, Ideas, Goals, Library, Skills (`SKILL.md`), and Memory.

## Build & CI

Every push/dispatch affecting `android/**` runs [`.github/workflows/android.yml`](.github/workflows/android.yml) on `ubuntu-24.04`:
1. `go test -mod=readonly ./publicwatch`
2. `bash scripts/android/build-natives.sh` (PRoot + Alpine rootfs + `rclone.aar`)
3. `./gradlew :app:assembleDebug -PfridayVersionName=1.0.1-r<N> -PfridayVersionCode=<100+N>`
4. Unit tests (`io.github.nanomuse.*`, `com.openminis.app.provider.*`, `com.openminis.app.sandbox.*`)
5. `compileDebugAndroidTestKotlin` + `aapt dump badging`
6. Publishes `Friday-v1.0.1-r<N>-arm64.apk` directly to GitHub Releases.

For local builds, see [`android/BUILDING.md`](android/BUILDING.md) and [`docs/self-hosting.md`](docs/self-hosting.md).

## License & Upstream Attribution

**GPL-3.0-or-later** ([`LICENSE`](LICENSE)).  
**Friday** is built on and grateful to:
- [`nano-muse/nanoMuse`](https://github.com/nano-muse/nanoMuse) — personal agent architecture, UI, Sentinel, Hands, Hub & Sync.
- [`OpenMinis/OpenMinis`](https://github.com/OpenMinis/OpenMinis) — on-device Android engine, PRoot + Alpine sandbox.
- [`deepseek-ai/deepseek-harness`](https://github.com/deepseek-ai/deepseek-harness), [`termux/proot`](https://github.com/termux/proot), and [`alpinelinux.org`](https://alpinelinux.org/).

> Not affiliated with or endorsed by Meta Platforms, Inc. or upstream `nanoMuse`. See [`NOTICE`](NOTICE) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
