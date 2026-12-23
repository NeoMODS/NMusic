<div align="center">

# ♫ NMusic

**A music player for iPhone that puts the artwork first.**
Catalog, streaming, downloads, an on-device AI assistant and Siri, all inside the app. No server.

![Version](https://img.shields.io/badge/version-1.3-7c3aed?style=for-the-badge)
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
<img src="docs/screens/home.jpg" width="190" alt="Home, with music even before signing in">
<img src="docs/screens/assistant.jpg" width="190" alt="AI assistant">
<img src="docs/screens/podcasts.jpg" width="190" alt="Podcasts">
<img src="docs/screens/settings.jpg" width="190" alt="Settings">
</div>

## ✨ Features

| | |
|---|---|
| 🔎 **Search** | Songs, albums, artists, playlists and videos from YouTube Music |
| 💿 **Artists and albums** | Songs, albums, singles and EPs of each artist, and favorite albums saved with one tap |
| 🧠 **Learns your taste** | Early skips, full listens and likes shape the recommendations; listening history by day |
| 🏠 **Home** | Big-cover shelves and endless radio. Music shows up on the home screen even if you are not signed in to YouTube Music |
| 🤖 **AI assistant** | Ask in your own words ("something for a rainy day, sad but I want to dance"). It runs on the iPhone's built-in model (Apple Intelligence): no key, no download, and it only uses resources while it answers. It also controls playback ("skip", "pause", "I love this") |
| 🗣️ **Siri** | "Hey Siri, play music with NMusic" opens the app and hands your request to the assistant |
| 🌍 **10 languages** | English, Spanish, French, German, Portuguese, Italian, Japanese, Korean, Chinese and Russian. Follows the iPhone language and can be changed in Settings |
| 🤝 **Live Jam** | Build a playlist with friends: songs you add, skip, pause or fast-forward are synced to everyone in the Jam in real time (through a public ntfy.sh channel, no account) |
| 🔗 **Share by link** | Songs, playlists of any size, Jams and taste comparisons open straight in the app from a short link (playlist and taste links last 12 hours). Whoever opens a playlist can save it to their own playlists or to YouTube Music; a web page also offers YouTube Music and Spotify |
| 👥 **Collaborative playlists** | Invite a friend to a YouTube Music playlist so they can add and remove songs |
| 🟢 **Spotify sync** | Playlists and likes in both directions with YouTube Music, plus a higher audio quality option |
| 🔔 **New-release radar** | A notification when the artists you listen to most release something, even with the app closed (iOS picks the exact time) |
| 📈 **Stats and discovery** | Listening stats, Daylist, taste comparison with a friend, music quizzes, smart playlists and duplicate finder |
| 🧩 **Widgets** | Home screen widgets, per-song equalizer, car mode, 9 UI styles and alternate app icons |
| 🎙️ **Podcasts** | Dedicated tab and a "Continue watching" section |
| ⬇️ **Offline** | Download songs to the phone and listen without data |
| 📚 **Playlists** | Create, edit and sync playlists with your account: cover art, privacy and ordering |
| 🎧 **Shazam** | Identify the song that is playing around you with one tap |
| 🚗 **CarPlay** | Search, play, radio and queue from the car display |
| 🔒 **Background audio** | Playback continues when the app is closed, with lock screen and Bluetooth controls |
| 🎨 **Clean design** | Flat, dark surfaces, sharp high-resolution covers and a settings menu organised by topic |
| 🚫 **Ad-free** | Built-in filter inside the catalog engine |

## 🧱 Tech stack

| Layer | Tools |
|---|---|
| UI | [Astro](https://astro.build) · JavaScript · CSS (flat dark surfaces, notch-safe layout) |
| Container | [Capacitor 7](https://capacitorjs.com) with native `CapacitorHttp` (no CORS) |
| Native audio | Swift · `AVAudioEngine` · `AVPlayer` · `MPRemoteCommandCenter` |
| Catalog | YouTube Music internal API (InnerTube) using the `VISIONOS` client |
| On-device AI | Apple `FoundationModels` (iOS 26+), with a rule-based fallback on older devices |
| Siri | `AppIntents` / App Shortcuts |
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
> Requires **iOS 17 or later**. The AI assistant needs **iOS 26 and Apple Intelligence**; on other devices it falls back to a simpler engine. The `.ipa` is unsigned: Sideloadly signs it with your account.
> A free account cannot sign the CarPlay entitlement, so CarPlay is unavailable in that case.

## 🗂️ How it is built

```
src/scripts/ytmusic.js   InnerTube engine + streaming
src/scripts/adblock.js   ad blocker
src/scripts/app.js       UI, queue and player
src/styles/global.css    visual design
src/i18n/                translations (10 languages)
ios/App/App/             native project (Swift): PlayerCore, CarPlay, downloads, Shazam, LocalAI, Siri
scripts/                 .ipa build and test suite
docs/                    technical notes (CarPlay)
```

## 🆕 What's new in 1.3

- **Better search:** results are ordered by how closely they match what you typed and by views.
- **Learns your taste:** skipping a song early, playing it to the end or liking it shapes your recommendations, and lists repeat themselves less.
- **Listening history**, grouped by day (Playlists › History).
- **Artist pages** show albums, singles and EPs next to the songs.
- **Favorite albums:** save any album with the heart and find it in Playlists.
- **Fix:** saving an album no longer adds its songs to your Likes.
- **Fix:** one-song singles play straight away from Home instead of opening as an album.

## 🆕 What's new in 1.2

- **Live Jam:** playback is synced between everyone in the Jam (song, position, pause and added songs). Jam links are now short.
- **New-release radar** sends a notification with the app closed.
- **Short share links** open the app directly and offer YouTube Music or Spotify. Playlists have no size limit and the link is short, so WhatsApp no longer cuts it (the list is kept on ntfy.sh for 12 hours). The receiver can save it to their playlists or to YouTube Music.
- **Collaborative playlists** through YouTube Music invites.
- **Fix:** songs you remove from Likes no longer come back from the Spotify sync.
- AI assistant provider and model selector, widgets, statistics, Daylist, quizzes, taste comparison and more.

## 🆕 What's new in 1.1

- Home shows music even when you are not signed in.
- Much smarter AI assistant on the iPhone's own model, with playback commands.
- Siri / Shortcuts support.
- 10 languages and a reorganised Settings menu.
- Cleaner design with larger, sharper covers and a full-screen Shazam listening view.

## ⚠️ Disclaimer

Personal project for educational purposes. Not affiliated with Google, YouTube or Apple. Respect the copyright and terms of service of the platforms you use.

<div align="center">

Made with 💜 by [NeoMODS](https://github.com/NeoMODS)

</div>
