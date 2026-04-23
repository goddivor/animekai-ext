# AnimeKai Extension for Aniyomi

<p align="center">
  <img src="res/mipmap-xxxhdpi/ic_launcher.png" alt="AnimeKai Logo" width="120">
</p>

<p align="center">
  <strong>English anime streaming extension for Aniyomi</strong>
</p>

---

## 📖 About

This is an **Aniyomi extension** that provides access to [AnimeKai](https://animekai.to), a popular English anime streaming website. Watch thousands of anime titles in sub, soft sub, or dub directly within the Aniyomi app.

### Features

- ✅ **Browse & Search** - Discover thousands of anime titles
- ✅ **Advanced Filters** - Filter by genre, year, status, format, season, language and more
- ✅ **Multiple Video Servers** - MegaUp with sub, soft sub, and dub variants
- ✅ **Sub / Soft Sub / Dub** - Pick the audio/subtitle combo you prefer
- ✅ **Deep Link Support** - Open anime directly from browser links
- ✅ **Preferred Quality & Player** - Set your favorite video quality and server for automatic sorting
- ✅ **Latest Updates & Trending** - Stay up to date with new episodes

---

## 🚀 Installation

### Prerequisites

- **[Aniyomi](https://github.com/aniyomiorg/aniyomi)** app installed on your Android device
- Android 6.0 (API 23) or higher

### Installation Steps

1. Download the latest `.apk` file from the [Releases](../../releases) page
2. Open **Aniyomi** app
3. Go to **Browse** → **Extensions**
4. Tap the **Install** button (📦 icon) in the top right
5. Select the downloaded `.apk` file
6. Grant necessary permissions if prompted
7. The extension will appear in your **Sources** list

---

## 🎯 Usage

### Browsing Anime

1. Open Aniyomi and go to **Browse** → **Sources**
2. Select **AnimeKai** (marked with 🇬🇧 English)
3. Browse **Latest** updates, **Trending** or **Popular** anime
4. Use the **Filter** button to refine your search

### Search Filters

The extension provides comprehensive search filters:

- **Sort By**: Popularity, Latest, Alphabetical, Rating, Views, New
- **Type**: TV, Movie, OVA, ONA, Special, Music
- **Status**: Releasing, Completed, Unknown
- **Language**: Sub, Soft Sub, Dub
- **Season & Year**
- **Genres**: Action, Adventure, Comedy, Drama, Fantasy, Romance, and more

### Deep Link Support

You can open anime directly from your browser:
1. Visit any anime page on animekai.to
2. The link will automatically open in Aniyomi
3. The anime will be loaded directly in the app

---

## ⚙️ Configuration

Access settings via **Extension Settings** in Aniyomi.

### Preferred Domain

The site mirrors itself on multiple domains (animekai.to, animekai.fi, animekai.gs, etc.). Pick the one that works best for your connection.

### Preferred Language

Choose your favourite audio/subtitle track: **Sub**, **Soft Sub** or **Dub**.

### Preferred Quality & Server

Videos are sorted by server preference first, then by quality preference.

### Title Language

Prefer **English** or **Japanese (Romaji)** titles on the browse pages.

---

## 🛠️ Technical Details

### Built With

- **Language**: Kotlin
- **Min SDK**: Android 6.0 (API 23)
- **Framework**: Aniyomi Extension API
- **Architecture**: ParsedAnimeHttpSource

### Extraction Flow

1. HTML scraping of `animekai.to` for browse / search / details
2. AJAX endpoints (`/ajax/episodes/list`, `/ajax/links/list`, `/ajax/links/view`) for episodes and server lists
3. External service `enc-dec.app` for AnimeKai token decryption
4. Cloudflare pre-warm before running the parallel extractions (so every server can reuse the `cf_clearance` cookie)
5. Iframe unwrap — `dec-kai` now returns an `animekai.to/iframe/<token>` wrapper; we fetch its HTML and pull the real MegaUp embed out
6. `MegaUpExtractor` with `/media/<token>` and `enc-dec.app/api/dec-mega` to obtain the final m3u8/mpd/mp4 URLs
7. `PlaylistUtils` to expand HLS / DASH playlists into per-quality videos

---

## 🐛 Troubleshooting

### No videos appear
- Switch to another mirror domain in the settings
- Try a different server / language combo
- The `enc-dec.app` external service might be temporarily down — retry in a few minutes

### Extension not showing in sources
- Make sure you installed the correct `.apk` file
- Restart the Aniyomi app
- Check that the extension is enabled in settings

### Videos won't play
- Some video hosts may be blocked in your region
- Try using a VPN if necessary
- Switch to a different server

---

## 📝 License

This extension is provided as-is for personal use. Please respect the original content creators and copyright holders.

---

## ⚠️ Disclaimer

This extension is not affiliated with or endorsed by AnimeKai or Aniyomi. It is a third-party extension created for educational purposes. Users are responsible for complying with their local laws regarding streaming content.

---

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests
- Improve documentation

---

<p align="center">
  Made with ❤️ for the anime community
</p>
