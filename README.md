# MediaVerse

Landing page and privacy policy for **MediaVerse**, an offline-first Android video and music player ("Your Offline Visual & Sonic Universe").

Live site: https://deepak0362002-svg.github.io/mediaverse-app (if GitHub Pages enabled) — otherwise open `index.html` directly.

## What's in this repo

- `index.html` — single-page marketing site: hero, feature grid, privacy link banner, Google AdMob ad slots.
- `privacy.html` — full privacy policy (data handling, Scoped Storage, AdMob disclosure).

## App highlights (described on the site)

- **Video Library** — browse local videos by folder with thumbnails, resolution badges, instant search; hardware-accelerated playback (incl. 4K).
- **Music Player** — Albums / Artists / Songs tabs, playlists, likes, playback-speed control.
- **Playlists Hub** — unlimited playlists mixing audio and video.
- **History & Likes** — resume where you left off; stored in a private local SQLite DB, never leaving the device.
- **Deep Navy Theme** — OLED-optimized dark theme with emerald-green accent.
- **Scoped Storage** — data lives in secure local SQLite isolation; no accounts, no cloud sync, no analytics.

## Privacy

MediaVerse has no internet permission of its own; the only network use is Google AdMob ad delivery (requires `INTERNET`). All media, history, likes, and playlists stay on-device. Full details in `privacy.html`.

## Tech

- Plain HTML/CSS/JS (no build step, no dependencies).
- Google AdMob / AdSense ad units embedded in `index.html`.
- Google Fonts (Space Grotesk, Inter).

## Run locally

```bash
git clone https://github.com/deepak0362002-svg/mediaverse-app.git
cd mediaverse-app
# open index.html in a browser, or serve statically:
python -m http.server 8000
```

## Developer

**DevDeepak** (deepak0362002-svg)

- GitHub: https://github.com/deepak0362002-svg

## License

All rights reserved. Contact the developer for licensing inquiries.
