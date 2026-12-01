# Chronos Music

> A liquid-glass music player powered by YouTube — search, queue, synced lyrics and a floating mini player. Pure static HTML, no build step.

[![Live Demo](https://img.shields.io/badge/Demo-Live%20Website-brightgreen?style=for-the-badge&logo=googlechrome)](https://unusual-0.github.io/music/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

<p align="center"><img src="icons/icon-512.png" width="128" alt="Chronos Music icon"></p>

## Features
- Search YouTube or paste a link and play instantly
- Lyrics lookup via LRCLIB
- Queue, playlists and favourites saved on your device
- Media-key / lock-screen controls (Media Session)
- Light & dark themes, customisable colours and backgrounds
- Installable PWA with offline app shell

## Setup
Song search uses the YouTube Data API. Open **Music settings** in the app and paste your own [YouTube API key](https://console.cloud.google.com/apis/library/youtube.googleapis.com). It is stored only in your browser.

## Run locally
```bash
python -m http.server 8000
# open http://localhost:8000
```

## Deploy to GitHub Pages
1. Upload all files to the repo root.
2. Settings → Pages → Source: **GitHub Actions** (workflow included) or **Deploy from branch** → `main` / root.

## Credits
- **Design & development:** [Minhaz (Unusual)](https://github.com/unusual-0)
- **AI assistance:**

  [![Claude](https://img.shields.io/badge/Claude-Anthropic-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai) — packaging, GitHub Pages setup, PWA fixes, docs

  [![Gemini](https://img.shields.io/badge/Gemini-Google-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)](https://gemini.google.com) — app icon generation and AI-assisted development
- **Fonts:** [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) and [JetBrains Mono](https://www.jetbrains.com/lp/mono/) (SIL Open Font License)
- **Lyrics:** [LRCLIB](https://lrclib.net)

## Legal
[License (MIT)](LICENSE) · [Privacy Policy](PRIVACY.md) · [Terms of Service](TERMS.md)

© 2026 Minhaz (Unusual)
