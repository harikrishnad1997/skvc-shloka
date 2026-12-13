# SKVC Shloka

Public site for **SKVC Shloka**, an iPhone and Android app for learning Sanskrit stotras, Kannada bhajanes and Veda mantras with chanted audio, synced lyrics in eight Indian scripts plus IAST and English, repeat-after-me learning modes, follow-my-chanting and an optional account that syncs progress across devices. The library has 127 entries — 46 stotras, 64 bhajanes and 17 Veda mantras (4,010 verses), 75 of them with chant — plus a Temple tab for SKV Chicago, a daily lamp with streak, and browsing by artist, deity and language. The app's source is private; this repo holds only the website.

**Site:** https://harikrishnad1997.github.io/skvc-shloka/ · **Privacy policy:** https://harikrishnad1997.github.io/skvc-shloka/privacy.html

## What's here

- `index.html`: the landing page, including a live synced-lyrics player with two examples (Śrī Veṅkaṭeśa Stotram and Bēga Bāro), the video tutorials and a rolling library strip of all 127 covers
- `privacy.html`: the app's privacy policy (the URL to give App Store Connect and Play Console)
- `screenshots/`: app screenshots (iPhone, Dec 7, 2026; 01, 02, 04, 06, 08 replaced and 09 Temple added that day — 03 and 05 are the older Play Store shots)
- `artwork/`: all 127 entry covers (stotra and bhajane covers are public-domain and openly licensed paintings, prints and photographs; the 17 Veda covers are AI-generated in one matching template — see the app's `artwork.credits` for each cover's artist and licence)
- `audio/venkatesha-stotram.m4a`: temple recording, the same chant that ships in the app
- `audio/bega-baro.m4a`: Kannada bhajane recording, the same recording that ships in the app
- `audio/madhurashtakam.m4a`: earlier demo chant, generated with Vāgdhenu (Apache-2.0)
- `videos/`: five short silent tutorial videos with captions (getting around, Now Playing, learning modes, reading, Temple tab), recorded in the iOS Simulator on Dec 13, 2026, each with a poster `.jpg`. They're shown under the live player in the Listen section
- `og.jpg`: social preview image

Static HTML, no build step. Preview locally with `python3 -m http.server` and open http://localhost:8000.
