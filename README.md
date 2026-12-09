# Cardon bleu

A tiny pinboard for text you copy again and again. Put each snippet on a card, sort the cards into tabs, and copy any of them with one click.

**Live:** https://cardon-bleu.storygraphers.digital

- One click copies a card
- Press ⌘V / Ctrl+V anywhere outside a card to turn your clipboard into a new card
- On Android phones and tablets, the big + creates a card from your clipboard (or an empty one if it is empty); on iPhone/iPad it always adds an empty card, because iOS would show its Paste bubble on every tap
- Tabs for sorting; drag cards to reorder them or drop them on a tab to move them
- A short note on every card
- Move cards between phone and computer with a link or QR code – the cards travel inside the link, nothing is uploaded
- Every import asks first: add to your cards (duplicates are skipped) or replace everything, with undo
- Light and dark mode
- Can be installed as an app and works offline
- No account, no server and no tracking. Everything stays in your browser

## How it works

The whole app is a single `index.html` with no build step. The only third-party code is a small QR code library (`vendor/qrcode.js`, MIT), served from the same host and loaded only when you share as a QR code. The menu icons come from [Lucide](https://lucide.dev) (ISC license) and are inlined as SVG. It uses the system fonts, so no third-party requests are made. Cards are saved in the browser's `localStorage`. That means:

- Your cards stay on your device and are never uploaded.
- They belong to one browser on one device and one web address. A different browser, device or URL starts empty.
- Clearing site data, or a private/incognito window, deletes them. Use **··· → Export as JSON** for backups.

## Run it

- **Online:** open the live link above.
- **Locally:** download `index.html` and double-click it. Everything works, and since the file is on your computer it never needs the internet. Only "install as an app" is unavailable this way, because browsers allow that just for pages served from a web address.
- **Self-host:** copy all files to any static web host. You need HTTPS for the app features.

```
index.html            the app
manifest.webmanifest  app name and icons for installing
sw.js                 service worker (offline cache)
icons/                favicon, app icons and the social preview image
vendor/qrcode.js      QR code generator (qrcode-generator 2.0.4 by Kazuhiko Arase, MIT)
robots.txt            search engine rules
sitemap.xml           sitemap for search engines
.htaccess             security headers and caching (Apache / LiteSpeed)
.github/workflows/    deploys to the live host via FTPS on every push to main
```

For local development with all features turned on:

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Backup format

Export creates a JSON file:

```json
{ "version": 2, "activeIndex": 0, "tabs": [ { "name": "Snippets", "cards": [ { "note": "…", "text": "…" } ] } ] }
```

Share links use the same data in a compact form: cards without a note are plain strings. The JSON is compressed (deflate-raw), base64url-encoded and put after `#share=` in the URL fragment, which browsers never send to the server. A `d` prefix marks compressed data, `j` plain JSON.

## License

[MIT](LICENSE) © 2026 storygraphers.
