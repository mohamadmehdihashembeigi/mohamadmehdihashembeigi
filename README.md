# Mohamad Mehdi Hashembeigi — محمد مهدی هاشم‌بیگی

**Software & Systems Engineer · Android (Java & C++ NDK) · Python · Telegram Ecosystem · Accessibility-First Engineering**

[Portfolio — oxintec.ir](https://oxintec.ir/) · [Telegram — @mmdxsa](https://t.me/mmdxsa) · [Official Channel — @avanet_team](https://t.me/avanet_team)

---

## About

I design and ship resilient, high-performance software across mobile native layers, cloud backends, real-time audio pipelines, and the Telegram ecosystem. My work spans from low-level **C++ Android NDK (`libcamera2ndk`, JNI)** contributions merged into international open-source projects to full-stack **Python (Flask / FastAPI)** control planes, **Telegram MiniApps**, and **accessibility-first (NVDA / TalkBack / WCAG)** software trusted by hundreds of active users.

Every system I build is engineered for real production workloads: clean architecture, automated multi-ABI CI/CD, strict integrity verification, and first-class usability for both sighted and screen-reader users.

---

## Verified International Open-Source Contributions

| Project | Contribution | Scope | Status |
| :--- | :--- | :--- | :--- |
| **BearWare/TeamTalk5** | [PR #3637 — Native Android C++ NDK Camera2 Webcam](https://github.com/BearWare/TeamTalk5/pull/3637) | Engineered native C++ `libcamera2ndk` + `AImageReader` webcam capture (zero C-API changes) and accessible Android UI; credited in official **v5.24 ChangeLog** & translated by the community into Polish and Chinese | **Merged (v5.24)** |
| **BearWare/TeamTalk5** | [PR #3621 — Android Video BGRA/RGBA & Frame Queue Fix](https://github.com/BearWare/TeamTalk5/pull/3621) | Fixed red/blue color channel swap and queued frame draining in Android video playback (`MediaAdapter` / `WebcamAdapter`); shipped in official **v5.24** | **Merged (v5.24)** |
| **BearWare/TeamTalk5** | [PR #3653 — Android About Contributors Attribution](https://github.com/BearWare/TeamTalk5/pull/3653) | Official Android About contributors credit, approved and merged into master by the TeamTalk maintainer | **Merged (v5.24)** |
| **BearWare/TeamTalk5** | [PR #3661 — Multi-Window Deadlock & Split-Screen Fix](https://github.com/BearWare/TeamTalk5/pull/3661) | Eliminated permanent main-thread deadlock on configuration/theme changes and implemented adaptive split-screen layout while preserving original full-screen UI (`13/13` CI passing) | **Open** |
| **home-assistant/core** | [PR #195682 — Music Assistant Media Class Mapping](https://github.com/home-assistant/core/pull/195682) | Fixed channel-to-radio media class mapping in Music Assistant search integration with unit tests | **Open** |

---

## Flagship Products & Production Systems

- **[Saragram (`v2.1.3`)](https://github.com/mohamadmehdihashembeigi/Saragram)** — Independent GPLv2 Android Telegram client (`Java` + `C++ NDK`) compiled automatically via GitHub Actions across all **5 ABIs** (`arm64-v8a`, `armeabi-v7a`, `x86_64`, `x86`, `universal`) with `SHA256SUMS.txt` verification (`222+` direct downloads). Features a social & music downloader (YouTube, Spotify, SoundCloud) with live progress notifications, original filenames, ID3 tags, album art, and synced `.lrc` lyrics, hybrid Persian/English OCR, zero-delay theme studio, deep TalkBack accessibility (smooth edge auto-scroll, hold-vs-lock voice focus isolation, 8 multilingual fun packs, global settings search), HTTP Range-Resume updater, and a **100-feature Flask Cloud Admin Panel v2 + 100% Inline Glass-Button Telegram Ops Bot**.
- **[UnigramUltra (`v1.0.1`)](https://github.com/mohamadmehdihashembeigi/UnigramUltra)** — Open-source Python accessibility add-on for the **NVDA** screen reader on Windows, enhancing Unigram Telegram desktop navigation with localization and shortcuts (`138+` direct downloads).
- **[KalinStore](https://kalinstore.ir/)** — Production full-stack e-commerce storefront featuring SMS OTP authentication and a dedicated Cloudflare Worker edge relay for SMS gateway uptime.
- **[Avanet Hokm MiniApp](https://oxintec.ir/hokm/)** — Live multiplayer Telegram WebApp powered by a real-time Python game engine, responsive web client, and low-latency API gateway.
- **TeamTalk 5 Pro Audio DSP & Live Broadcast Bot** — Multi-source Python server bot integrating the TeamTalk 5 SDK with real-time FFmpeg DSP (tempo-preserving pitch, 8D audio, live EQ/speed), live TV/Radio streaming, and standalone packaging.

---

## Core Engineering Stack

| Domain | Technologies |
| :--- | :--- |
| **Mobile & Native** | Android SDK (Java), C++ / Android NDK (`libcamera2ndk`, JNI), Gradle, GitHub Actions Multi-ABI CI |
| **Backend & Automation** | Python, Flask, FastAPI, SQLite, REST APIs, Cloudflare Workers, Linux / cPanel Production Deploy |
| **Telegram Ecosystem** | Telegram Bot API (Inline Operations Panels), Telegram MiniApps (WebApps), TDLib / Client Internals |
| **Audio & Accessibility** | TeamTalk 5 SDK, FFmpeg Real-Time DSP, WCAG 2.2 AA+, NVDA Add-on API, Android TalkBack |

---

## Work With Me

Available for select software engineering projects, custom Telegram bots & MiniApps, Python backends, Android/NDK fixes, and accessibility audits.

- **Official Portfolio & Project Inquiry:** [https://oxintec.ir/](https://oxintec.ir/)
- **Direct Telegram:** [@mmdxsa](https://t.me/mmdxsa)
- **Channel & Releases:** [@avanet_team](https://t.me/avanet_team)
