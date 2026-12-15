# chronero-site

Public site of **Chronero** (iOS/iPadOS/watchOS time tracker with invoices), served by GitHub Pages:
https://kozlovskyaid.github.io/chronero-site/

- `index.html`, `support.html` — written by hand.
- `privacy.html`, `terms.html` — generated from the texts the app ships with:
  `python3 ../yatt/scripts/site_legal.py` (source: `LegalTexts` in the app repo). Do not edit them here.
- `shots/` — the App Store frames, `sips -Z 1800 -s format jpeg -s formatOptions 85`.
