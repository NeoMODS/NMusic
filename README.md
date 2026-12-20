<div align="center">

# ♫ NMusic

**A music player for iPhone with a purple _Liquid Glass_ design.**
Catalog, streaming, downloads and ad blocking, all inside the app. No server.

![iOS](https://img.shields.io/badge/iOS-17%2B-7c3aed?style=for-the-badge&logo=apple&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-7-4f46e5?style=for-the-badge&logo=capacitor&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-7-ff5d01?style=for-the-badge&logo=astro&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-native-f05138?style=for-the-badge&logo=swift&logoColor=white)
![CarPlay](https://img.shields.io/badge/CarPlay-included-22c55e?style=for-the-badge&logo=apple&logoColor=white)

[**Download .ipa**](../../releases/latest) · [Install with Sideloadly](#-install-with-sideloadly) · [Features](#-features) · [Tech stack](#-tech-stack)

</div>

---

## 📸 Screenshots

<div align="center">
<img src="docs/screens/inicio.jpg" width="190" alt="Home">
<img src="docs/screens/playlists.jpg" width="190" alt="Playlists">
<img src="docs/screens/podcast.jpg" width="190" alt="Podcasts">
<img src="docs/screens/offline.jpg" width="190" alt="Offline">
</div>

## ✨ Features

| | |
|---|---|
| 🔎 **Search** | Songs, albums, artists, playlists and videos from YouTube Music |
| 🏠 **Home** | Recommendations and endless radio based on the song that is playing |
| 🎙️ **Podcasts** | Dedicated tab and a "Continue watching" section |
| ⬇️ **Offline** | Download songs to the phone and listen without data |
| 📚 **Playlists** | Create, edit and sync playlists with your account: cover art, privacy and ordering |
| 🎧 **Shazam** | Identify the song that is playing around you with one tap |
| 🚗 **CarPlay** | Search, play, radio and queue from the car display |
| 🔒 **Background audio** | Playback continues when the app is closed, with lock screen and Bluetooth controls |
| 🚫 **Ad-free** | Built-in filter inside the catalog engine |

## 🧱 Tech stack

| Layer | Tools |
|---|---|
| UI | [Astro](https://astro.build) · JavaScript · CSS (liquid glass, notch-safe layout) |
| Container | [Capacitor 7](https://capacitorjs.com) with native `CapacitorHttp` (no CORS) |
| Native audio | Swift · `AVAudioEngine` · `AVPlayer` · `MPRemoteCommandCenter` |
| Catalog | YouTube Music internal API (InnerTube) using the `VISIONOS` client |
| Recognition | [`shazamio-core`](https://www.npmjs.com/package/shazamio-core) (WebAssembly) |
| Car | `CarPlaySceneDelegate` with native templates |
| Tests | Node + jsdom: engine, playback, offline, UI, playlists, podcasts |

## 📲 Install with Sideloadly

1. Download `NMusic-sideloadly.ipa` from [**Releases**](../../releases/latest).
2. Install [Sideloadly](https://sideloadly.io) on your Mac or PC and connect your iPhone with a cable.
3. Drag the `.ipa` into Sideloadly, enter your Apple ID and press **Start**.
4. On the iPhone: **Settings › General › VPN & Device Management** › your Apple ID › **Trust**.

> [!NOTE]
> With a free Apple ID the app **expires after 7 days** and has to be reinstalled.
> Requires **iOS 17 or later**. The `.ipa` is unsigned: Sideloadly signs it with your account.
> A free account cannot sign the CarPlay entitlement, so CarPlay is unavailable in that case.

## 🗂️ How it is built

```
src/scripts/ytmusic.js   InnerTube engine + streaming
src/scripts/adblock.js   ad blocker
src/scripts/app.js       UI, queue and player
src/styles/global.css    liquid glass design
ios/App/App/             native project (Swift): PlayerCore, CarPlay, downloads, Shazam
scripts/                 .ipa build and test suite
docs/                    technical notes (CarPlay)
```

## ⚠️ Disclaimer

Personal project for educational purposes. Not affiliated with Google, YouTube or Apple. Respect the copyright and terms of service of the platforms you use.

<div align="center">

Made with 💜 by [NeoMODS](https://github.com/NeoMODS)

</div>

