# SKVC Shloka

Public site for **SKVC Shloka**, an iPhone and Android app for learning Sanskrit stotras with chanted audio, synced Devanagari / IAST / English lyrics, repeat-after-me learning modes, follow-my-chanting and an optional account that syncs progress across devices. The library has 14 stotras (980 verses), plus a Temple tab for SKV Chicago, a daily lamp with streak, and browsing by artist, deity and language. The app's source is private; this repo holds only the website.

**Site:** https://harikrishnad1997.github.io/skvc-shloka/ · **Privacy policy:** https://harikrishnad1997.github.io/skvc-shloka/privacy.html

## What's here

- `index.html`: the landing page, including a live synced-lyrics player for Madhurāṣṭakam
- `privacy.html`: the app's privacy policy (the URL to give App Store Connect and Play Console)
- `screenshots/`: app screenshots (iPhone, Dec 7, 2026; 01, 02, 04, 06, 08 replaced and 09 Temple added that day — 03, 05, 07 are the older Play Store shots)
- `artwork/`: stotra covers (public-domain Ravi Varma paintings; Śānti Mantras cover CC BY-SA 3.0, S. P. Krishnamurthy; Bhagavad Gītā cover c. 1830, public domain; Rāghavendra cover, public domain; Veṅkaṭeśa cover, traditional devotional print supplied by the temple; Prīṇayāmo Vāsudevam cover, Venugopal Khatavkar, supplied by the owner)
- `audio/madhurashtakam.m4a`: chant generated with Vāgdhenu (Apache-2.0)
- `og.jpg`: social preview image

Static HTML, no build step. Preview locally with `python3 -m http.server` and open http://localhost:8000.
