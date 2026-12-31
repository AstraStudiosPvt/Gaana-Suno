# Gaana Suno

<p align="center">
  <a href="https://github.com/AstraStudiosPvt/Gaana-Suno/releases/latest">
    <img src="https://img.shields.io/badge/Android%20Latest-v9.5.17-1ED760?style=for-the-badge&logo=android&logoColor=white" alt="Download Latest Android Version" />
  </a>
  &nbsp;
  <a href="https://github.com/AstraStudiosPvt/Gaana-Suno/releases/tag/windows-v1.0.0">
    <img src="https://img.shields.io/badge/Windows%2010%2F11-v1.0.0-1ED760?style=for-the-badge&logo=windows&logoColor=white" alt="Download Gaana Suno for Windows 10/11" />
  </a>
</p>

<p align="center">
  <strong><a href="https://github.com/AstraStudiosPvt/Gaana-Suno/releases/latest">➡️ Download Latest Android APK (v9.5.17)</a></strong>
  &nbsp;•&nbsp;
  <strong><a href="https://github.com/AstraStudiosPvt/Gaana-Suno/releases/tag/windows-v1.0.0">💻 Download Windows 10/11 Desktop (v1.0.0)</a></strong>
</p>

---

**Gaana Suno** is a modern, fast, **Liquid Glass** music player for **Android** and **Windows 10/11** crafted by **Astra Studios (Shivu OFC)**. Built for clean aesthetics, smooth 60–120fps scrolling, sharp typography, and powerful audio customization, Gaana Suno delivers a flagship listening experience with luminous emerald glass accents.

> **Official Releases Only:** This repository distributes official signed APK and Windows EXE releases of **Gaana Suno**. Source code and signing assets are **not** published in this repository.

---

## App Details

| Detail | Value |
| :--- | :--- |
| **App Name** | Gaana Suno |
| **Latest Version** | `v9.5.17` (`versionCode 100015`) |
| **Package ID** | `com.gaana.suno.app` |
| **Platform** | Android `8.0+` (API 26 – API 36) |
| **APK Size** | `~27.1 MB` (`28,422,144` bytes) |
| **Developer / Brand** | Astra Studios |
| **APK SHA-256** | `da8c7a2cf5ffccd4289355b19617a901c853841e7a7858286ff699b47db0c666` |

---

## Key Features

- **Direct In-Process Offline Downloads** — Every Download button across Home, Search, Player, Playlists, and Albums now dispatches directly to the in-app download manager (zero silent background service blocks on Android 12–16), with instant toast confirmation, live **`0–100%` progress bar notifications**, **512 KB HTTP Range chunking (`~1.2–1.8 MB/s`)**, and smart multi-client stream fallback.
- **Vibe & Audio Studio (Home Top-Bar Equalizer Button)** — Full Liquid Glass audio studio featuring **4 viral Vibe Modes** (*Normal*, *Slowed + Reverb*, *Nightcore*, *8D Club*), **8 EQ presets** (*Flat*, *Bass*, *Desi Beats*, *Bollywood*, *Vocal HD*, *Hip-Hop*, *Lo-Fi*, *Night*), live **Bass Boost**, **3D Surround**, **Loudness Boost (+10 dB)**, **Speed (`0.70x–1.50x`)**, and **Pitch (`0.75x–1.35x`)** sliders — persisted automatically across every track!
- **Top Heads-Up Update Notifications** — High-priority banner alerts every **4 hours** in the background whenever a new release drops, with sound, vibration, update preview, and direct **Update Now** tap launching the in-app updater (no browser redirects!).
- **Resumable In-App Auto-Updater (HTTP Range)** — Mandatory Liquid Glass **Update Required** card with scrollable changelog, live **MB/s speed, ETA countdown**, true **Pause / Resume** downloads that keep saved progress on flaky networks, **SHA-256 verification**, and automatic installer launch.
- **Pro Story Card Studio (`Share`)** — **1080×1920** PNG story cards with **Glass / Minimal / Vinyl** templates, **blurred cover bokeh backdrops**, **3 quote fonts** (*Sans / Serif / Mono*), **Save PNG** direct gallery export (`Pictures/Gaana Suno/`), **auto-prefilled synced lyric line**, async fast rendering, and smart **Auto / 4K / HD** cover art toggle.
- **Offline Storage Indicator** — Library **Downloaded** filter chip and Downloads header display your live offline storage usage automatically and refresh as soon as songs save offline.
- **Liquid Glass UI Design** — Translucent frosted glass floating navigation bar with balanced orb spacing, specular catchlight sheen, emerald rim highlights, and unified emerald drag handles.
- **Consistent Signing for Seamless Updates** — Future updates install directly over existing versions without losing your app data, liked songs, playlists, or in-app downloads.

---

## What's New in `v9.5.17`

- Fixed Download buttons doing nothing (direct in-process download dispatch for all 14 buttons)
- Bypasses Android 12–16 background startService & false network-validation stalls
- Added instant toast feedback on tap (Downloading, Already saved offline, Saved offline & error details)
- Added real-time status-bar download progress notification (0%–100% with emerald accent)
- Fixed null-key HTTP response header safety inside the 512 KB chunked downloader
- Preserves all v9.5.16 stream fixes (zero HTTP 403 cutoffs, zero "Missing stream expire time" crashes)

---

## How to Install

1. If you already have **`v9.5.16`**, **`v9.5.15`**, **`v9.5.14`**, or **`v9.5.12`**, simply open the app to update automatically **in-app**!
2. For first-time installs, open the [**Latest Release**](https://github.com/AstraStudiosPvt/Gaana-Suno/releases/latest) page and download **`Gaana.Suno.v9.5.17.apk`**.
3. Tap the downloaded APK on your Android device (allow *"Install from unknown sources"* if prompted).
4. Install over your existing app — all liked songs, playlists, and downloads stay safe!

---

## Windows 10 / 11 Desktop (`v1.0.0`)

| Detail | Value |
| :--- | :--- |
| **Platform** | Windows 10 / 11 (64-bit) |
| **Latest Desktop Version** | `windows-v1.0.0` |
| **Installer (Recommended)** | [`Gaana-Suno-Windows-x64-Setup.exe`](https://github.com/AstraStudiosPvt/Gaana-Suno/releases/download/windows-v1.0.0/Gaana-Suno-Windows-x64-Setup.exe) (`~81.2 MB`) |
| **Setup SHA-256** | `eb0ca0d1465a79d426d63b5044f9946e504d80adb0d5121f2c324703837fa4fc` |
| **Portable (No Install)** | [`Gaana-Suno-Windows-x64-Portable.exe`](https://github.com/AstraStudiosPvt/Gaana-Suno/releases/download/windows-v1.0.0/Gaana-Suno-Windows-x64-Portable.exe) (`~80.9 MB`) |
| **Portable SHA-256** | `d2bd09cac8a699c04249cd51d9513377c09b54062f26a0ea1d250dce3fbc8e7d` |

- **Liquid Glass Desktop UI** — Frameless Obsidian Dark & Frosted Mint Light modes, dynamic cover-art ambient glow & live visualizer.
- **Fast Streaming & Offline Downloads** — 512 KB chunked streaming & offline storage in `%APPDATA%\Gaana Suno\downloads`.
- **Live Vibe & Audio Studio** — *Slowed + Reverb*, *Nightcore*, *8D Auto-Pan*, 8 EQ presets, Bass Boost, Loudness, Speed & Pitch sliders.
- **Synced Lyrics & Story Cards** — Click-to-seek timestamped lyrics (jet-black in Light mode) + **1080×1920** *Glass / Minimal / Vinyl* PNG export.
- **Windows Native** — System Tray, Global Media Keys, Windows Media Flyout & full keyboard shortcuts (`Space`, `Ctrl+K`, `←/→`, `↑/↓`, `L`, `M`).
- *First launch note:* Because the Windows build is unsigned, click **More info → Run anyway** if Windows SmartScreen prompts on first run.

---

## Support & Updates

- Follow official releases at [**AstraStudiosPvt/Gaana-Suno/releases**](https://github.com/AstraStudiosPvt/Gaana-Suno/releases).
- Built and presented by **Astra Studios**.
