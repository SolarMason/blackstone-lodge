# Blackstone Lodge

**Private 5-acre NEPA retreat · Clarks Summit, PA · Between Montage Mountain & Elk Mountain**

A progressive web app (PWA) for [Blackstone Lodge](https://blackstonelodge.org) — an Airbnb vacation rental property. Installable to your iPhone/Android home screen, works offline, feels native.

## Deploy

This is a static site. Drop the contents of this directory into any static host:

### Cloudflare Pages (recommended)
1. Push this repo to GitHub
2. Connect it to Cloudflare Pages
3. Build command: _(none — it's static)_
4. Output directory: `/`
5. Custom domain: `blackstonelodge.org`

### GitHub Pages
1. Push this repo
2. Settings → Pages → Deploy from branch → `main` → `/` (root)
3. `.nojekyll` is already included

### Manual
Upload all files to any web server. No build step required.

## What's included

| File | Purpose |
|------|---------|
| `index.html` | Complete single-file PWA (HTML + CSS + JS) |
| `manifest.json` | PWA web app manifest |
| `sw.js` | Service worker for offline caching |
| `favicon.ico` | Multi-size favicon (16, 32, 48) |
| `icon.svg` | Vector favicon for modern browsers |
| `icons/` | 25 PNG sizes (iOS + Android + PWA + maskable) |
| `og-card.png` | Social share card (1200×630) for link previews |
| `og-square.png` | Square share card (800×800) |
| `robots.txt` | Search engine directives |
| `sitemap.xml` | SEO sitemap |
| `_headers` | Cloudflare Pages caching rules |
| `_redirects` | SPA fallback routing |
| `.nojekyll` | GitHub Pages compatibility |

## Icons

Full iOS app icon set (designed "Between Mountains" — Concept 02):

| Size | Use |
|------|-----|
| 20, 29, 40, 58, 60, 76, 80, 87 | iOS Spotlight, Settings, Notifications |
| 120, 152, 167, 180 | iPhone & iPad home screen |
| 1024 | App Store / marketing |
| 192, 512 | Android / PWA |
| 192-maskable, 512-maskable | Android adaptive icons |
| 16, 32, 48 | Browser favicon |

## Social sharing

Open Graph and Twitter Card meta tags are included. When someone shares `blackstonelodge.org` in iMessage, WhatsApp, Facebook, Twitter, Slack, LinkedIn — the preview shows the `og-card.png` with the mountain scene, lodge name, location, and amenity pills.

## PWA features

- **Add to Home Screen** — full-screen standalone mode, no browser chrome
- **Offline support** — service worker caches the app shell and proxied property photos
- **Theme color** — status bar matches the dusk palette
- **"Get App" tab** — built-in install guide with step-by-step instructions

## License

© Blackstone Lodge. All rights reserved.
