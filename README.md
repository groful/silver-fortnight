# APEX CAGE: 4v4 Tactical Beast Arena
**By Groful Gaming Studios**

A browser-based 3D 4v4 tactical beast arena game. The whole game is a single
self-contained HTML file (Three.js, styles and game code are all bundled inside),
so it works offline with no build step and no dependencies to install.

## Contents

| File | Description |
|------|-------------|
| `index.html` | The complete game |
| `README.md` | This file |

## How to Run

### Option 1: Open directly
Double-click `index.html` to open it in a modern browser (Chrome, Edge, Firefox, Safari).

### Option 2: Local web server (recommended)
```bash
cd apex-cage
python3 -m http.server 8000
```
Then visit http://localhost:8000

### Option 3: Host online
Upload `index.html` to any static host (GitHub Pages, Netlify, Vercel, Cloudflare Pages, itch.io).
For itch.io, zip it as-is, upload as an "HTML" project and set `index.html` as the entry file.

## Requirements
- A modern browser with WebGL support
- Landscape orientation is recommended on phones and tablets
- Works on desktop and mobile (touch controls supported)

## Features
- 3D arena gameplay rendered with Three.js
- Lobby with player level, rank and XP progress
- Gold and gem currencies, shop, quests and settings
- Save progress via browser `localStorage`
- Audio toggle and fullscreen mode
- YouTube Playables SDK hook (used when running inside YouTube Playables)

## Saved Data
Progress is stored in your browser's `localStorage`. Clearing site data or
switching browsers/devices will reset it. Opening the file from `file://` may
use separate storage from a hosted version.

## Troubleshooting
- **Blank screen / black canvas:** enable hardware acceleration and make sure WebGL is supported.
- **No sound:** browsers block audio until the first tap or click, so interact with the page and use the audio toggle.
- **Progress not saving:** check that cookies/site data and private browsing are not blocking `localStorage`.
- **Low FPS on mobile:** close other tabs and try the lower quality options in Settings.

## Credits
© Groful Gaming Studios. All rights reserved. Built with [Three.js](https://threejs.org/) (MIT License).
