# SKVC Shloka

Public site for **SKVC Shloka**, an iPhone and Android app for learning Sanskrit stotras with chanted audio, synced Devanagari / IAST / English lyrics, repeat-after-me learning modes, follow-my-chanting and an optional account that syncs progress across devices. The library has 54 stotras and bhajanes (3,284 verses), plus a Temple tab for SKV Chicago, a daily lamp with streak, and browsing by artist, deity and language. The app's source is private; this repo holds only the website.

**Site:** https://harikrishnad1997.github.io/skvc-shloka/ · **Privacy policy:** https://harikrishnad1997.github.io/skvc-shloka/privacy.html

## What's here

- `index.html`: the landing page, including a live synced-lyrics player for Madhurāṣṭakam and a rolling library strip of all 54 covers
- `privacy.html`: the app's privacy policy (the URL to give App Store Connect and Play Console)
- `screenshots/`: app screenshots (iPhone, Dec 7, 2026; 01, 02, 04, 06, 08 replaced and 09 Temple added that day — 03 and 05 are the older Play Store shots)
- `artwork/`: all 54 stotra covers (public-domain and openly licensed paintings, prints and photographs; see the app's `artwork.credits` for each cover's artist and licence)
- `audio/madhurashtakam.m4a`: chant generated with Vāgdhenu (Apache-2.0)
- `og.jpg`: social preview image

Static HTML, no build step. Preview locally with `python3 -m http.server` and open http://localhost:8000.
