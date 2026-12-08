<div align="center">

[简体中文](README.md) · **English**

# Samsung Weather Wallpaper

**The live weather scenes from Samsung's weather home screen — on your own home screen and lock screen.**

29 weather types × 4 times of day × 3 temperature tiers · real-time AGSL redraw · no root required

[![Release](https://img.shields.io/github/v/release/laobaibaibai-maker/SamsungWeatherWallpaper-Release?style=flat-square&color=1428A0)](https://github.com/laobaibaibai-maker/SamsungWeatherWallpaper-Release/releases/latest)
[![Android](https://img.shields.io/badge/Android-13%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#install)
[![APK](https://img.shields.io/badge/APK-17.6%20MB-lightgrey?style=flat-square)](#install)
[![Root](https://img.shields.io/badge/root-not%20required-success?style=flat-square)](#install)

<img src="docs/screenshots/1.jpg" width="32%" alt="Wallpaper in action" />

<sub>In action</sub>

<br />

<img src="docs/screenshots/2.jpg" width="29%" alt="Live weather" />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="docs/screenshots/3.jpg" width="29%" alt="Any scene" />

<sub>Live weather · Any scene</sub>

</div>

Clouds drift, rain falls, lightning flashes, fog rolls over the grass, and the sun, moon and stars follow real astronomical time — all redrawn in real time from the original One UI 8.5 weather wallpaper assets. **The characters are frame-by-frame video, not sprites.**

With location enabled, the weather, sunrise/sunset and what the character is wearing all track live data. Or go offline entirely and pin any one of 29 weather types you like.

---

## Features

### Live weather

It reads Samsung Weather's own ContentProvider, so what the app shows always matches Samsung's weather home screen. Samsung 1.7.30 changed that data channel; both paths are supported. When it can't read anything it falls back to Open-Meteo, so a dropped connection won't leave you staring at a blank screen.

Location, weather code, sunrise/sunset, temperature, feels-like, high/low and last-updated time all refresh together.

### Any scene

Works without Samsung Weather installed and without location permission. Pick from 29 weather scenes by hand (clear / partly cloudy / overcast / fog / moderate rain / showers / thunderstorm / flurries / snow / sleet / freezing / hot / cold / windy / dust / hurricane / hail / heavy snow …), and choose the time of day: auto, sunrise, day, sunset or night.

### Characters

Four characters appear depending on the scene: cap-and-tee guy, raincoat girl, puffer-jacket guy, trench-coat girl. They change outfits by temperature across three tiers: winter, everyday, summer.

The character layer is a MediaCodec-decoded video. If no frame arrives for 8 seconds it degrades to a still, then retries at 1s / 3s / 10s, so it never gets stuck as an empty hole.

### Custom background

Weather effects sit on top of your own image: pick one from the gallery, or grab the current home or lock screen wallpaper. Cropping supports "fill" and "whole image". Rain, snow, cloud and fog are layered over the background while the sky and grass stay put — drag the effect opacity down if you want to see the photo clearly.

Two more sliders control the image itself: **Scale** only zooms proportionally, keeping the character size unchanged; **Frame height** only stretches vertically without touching width, which is how you fit unusual screen ratios.

### Home and lock screen, independently

Each side keeps its own snapshot, so you can put snow on the lock screen and clear skies on the home screen. Choosing "Both" keeps them in sync. Editing the draft never touches the live wallpaper — nothing applies until you tap "Set as wallpaper".

### Liquid glass UI

The panel sits on a live-blurred scene, not a fake frosted overlay. Seven theme presets (aurora green / ice blue / morning orange / sakura pink / violet / teal / quicksand gold) plus a free hue slider; the selected pill, bottom bar and primary button all follow the color.

### Three frame-rate tiers

- **60 fps** — smoothest rain streaks and character motion, but it redraws the whole screen shader and drains battery
- **30 fps** — the same feel as Samsung's home screen, and the default
- **Battery saver, 20 fps** — clouds and fog look nearly identical; good for always-on use

### Rain alerts

Using the minute-level precipitation forecast for the next two hours, it notifies only when it isn't raining now but will soon, and never twice for the same shower. The trigger is deliberately narrow — better to miss one than to cry wolf daily. Requires notification permission.

### Online weather-asset updates

Every Samsung Weather update can swap out the scene assets. This app detects the Samsung Weather version on your phone and downloads the matching asset pack — no need to wait for an app update.

The asset manifest is verified with an Ed25519 signature, each pack is checked against its SHA-256 and size, and extraction guards against path traversal. If no pack matches, the built-in scenes are used, so a failed update never leaves a blank screen. The settings page shows your current weather version and scene version, and lets you check manually.

### Also

- **Long-press the icon** — three shortcuts: Any scene / Settings / Sync now
- **In-app update check** — downloads and launches the installer directly
- **Bilingual** — follows the system language, including Hong Kong and Taiwan fallbacks
- **Fully local** — runs offline, apart from weather and asset updates

<div align="center">
<img src="docs/screenshots/4.jpg" width="29%" alt="Settings" />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="docs/screenshots/5.jpg" width="29%" alt="About" />

<sub>Settings · About</sub>
</div>

---

## Install

**[→ Download the latest build](https://github.com/laobaibaibai-maker/SamsungWeatherWallpaper-Release/releases/latest)** — just install `SamsungWeatherWallpaper.apk`.

- **No root** — not a Magisk or LSPosed module, just a normal app
- **Android 13 or newer** — AGSL shaders arrived in that release
- **Location permission recommended** — without it you can only pick scenes by hand

After installing, long-press the home screen: Wallpaper and style → Live wallpapers → Samsung Weather Wallpaper.

---

## Details

| Item | Value |
| --- | --- |
| Package | `com.laobai.samsungweather` |
| Version | 1.0.6 (versionCode 8) |
| Minimum | Android 13 (API 33) |
| Target | Android 16 (API 36) |
| Size | ~17.6 MB |
| Assets | Extracted from the One UI 8.5 Samsung weather wallpaper, drawn live with AGSL RuntimeShader |

**Known limitations**

- Scene assets are copyrighted by Samsung. This project is for teardown research and personal use only — **do not use commercially**
- Unofficial work, not affiliated with Samsung in any way
- Samsung Weather asset packs are tied to a specific Samsung Weather version and don't carry across versions
- Without location permission you can only pick scenes by hand; there is no live weather

**Changelog**

- `1.0.6` — online Samsung Weather asset updates; full bilingual support (settings page, weather names, theme color names all follow the system language)

---

By Laobai · same handle on Coolapk and Xiaohongshu
