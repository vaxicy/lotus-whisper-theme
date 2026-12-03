<p align="center">
  <img src="logo/logo128.png" width="128" alt="Lotus Whisper Theme logo">
</p>

<h1 align="center">Lotus Whisper Theme</h1>

<p align="center">
  A calm solid-color Chrome theme with deep pond green, moss green and soft cream, inspired by a quiet lotus pond.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/manifest-v3-0a3323" alt="Manifest V3">
  <img src="https://img.shields.io/badge/version-1.0.0-839958" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/colors-only-f7f4d5" alt="Solid colors">
  <img src="https://img.shields.io/badge/license-non--commercial-d3968c" alt="Non-commercial license">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/vaxicy/lotus-whisper-theme/main/store-assets/promo-1400x560.png" alt="Lotus Whisper Theme promo" width="700">
</p>

## Overview

Lotus Whisper is a pond at rest: a deep pond-green frame, a moss-green toolbar, and a soft cream page with a single dusty-rose accent. No artwork, no texture, no gradient — the palette does all the work, and the interface stays quiet.

## Design Concept

| Color | Hex | RGB | Role |
|---|---|---|---|
| Pond Green | `#0A3323` | 10, 51, 35 | Frame, text, icons |
| Moss Green | `#839958` | 131, 153, 88 | Toolbar, active tab |
| Soft Cream | `#F7F4D5` | 247, 244, 213 | New Tab page, address bar |
| Midnight Green | `#105666` | 16, 86, 102 | Links |
| Dusty Rose | `#D3968C` | 211, 150, 140 | Buttons |

Three choices keep it calm rather than murky:

1. **Two greens, clearly separated** — pond green for the frame, moss green for the toolbar. The step between them keeps the tab strip readable without a third hue.
2. **The page goes cream, not white** — `#F7F4D5` holds deep-green ink at roughly 11:1 and softens the whole window.
3. **One warm accent only** — dusty rose appears on buttons; links step to midnight green so they stay in the cool family.

Native Chrome wordmarks, controls and some accents remain browser-controlled, so their exact tint may vary between Chrome versions.

## Features

- Pure color, no wallpaper, no textures, no gradients
- Deep pond-green frame with a moss-green toolbar
- Deep green ink on a soft cream page — roughly 11:1 contrast
- Midnight-green links and a single dusty-rose button accent
- Transparent 128×128 water-lily icon
- No scripts, no permissions, no data collection

## Screenshots

| Browser | Introduction |
|:-:|:-:|
| <img src="https://raw.githubusercontent.com/vaxicy/lotus-whisper-theme/main/store-assets/screenshot-1-browser.png" width="420" alt="Lotus Whisper new tab"> | <img src="https://raw.githubusercontent.com/vaxicy/lotus-whisper-theme/main/store-assets/screenshot-2-introduction.png" width="420" alt="Lotus Whisper palette"> |

## Installation

### Load unpacked (development)

1. Download or clone this repository.
2. Open `chrome://extensions` in Chrome.
3. Enable **Developer mode** in the top right.
4. Click **Load unpacked** and select this folder (`lotus-whisper-theme`).
5. The theme is active immediately.

### Package for the Chrome Web Store

The upload zip contains `manifest.json` and `logo/logo128.png`:

```
lotus-whisper-theme-1.0.0.zip
```

Upload that archive to the [Chrome Web Store developer dashboard](https://chrome.google.com/webstore/devconsole).

## Store listing copy

Suggested summary (also the manifest description):

> A calm solid-color theme with deep pond green, moss green and soft cream, inspired by a quiet lotus pond.

Suggested description:

> Lotus Whisper is a calm solid-color Chrome theme: a deep pond-green frame, a moss-green toolbar and a soft cream New Tab Page with one dusty-rose accent. Deep green ink keeps tabs, bookmarks and icons easy to read. No wallpaper, no textures, no scripts, no permissions.

## Project structure

| File | Purpose |
|---|---|
| `manifest.json` | Theme definition (inlined `theme` field, solid colors only) |
| `logo/logo128.png` | 128×128 transparent store icon — a water lily on a lily pad |
| `store-assets/screenshot-1-browser.png` | Browser screenshot (1280×800) |
| `store-assets/screenshot-2-introduction.png` | Palette introduction (1280×800) |
| `store-assets/promo-1400x560.png` | Marquee promo tile |
| `store-assets/promo-440x280.png` | Small promo tile |
| `build-store.py` | Regenerate screenshots, promo tiles and the two zip variants (Pillow + Playwright) |
| `LICENSE` | Non-Commercial License (English / 中文) |

## Regenerating assets

```bash
py -3 build-store.py
```

`build-store.py` rebuilds the browser screenshot from the supplied raw capture, renders the introduction and promo tiles with Playwright, and writes both the upload and full-backup zips. It needs Pillow and Playwright with a local Chromium install.

The icon was generated with the built-in image tool: a simplified dusty-rose water lily, dark green lily pad and short teal ripple, no text, transparent background. It is not placed on the New Tab page.

## License

Lotus Whisper Theme is released under the Non-Commercial License. See `LICENSE` for full text (English / 中文).
