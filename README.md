# BrightSteps PWA — Deploy to GitHub Pages

## Files in this folder
- `index.html` — the full app
- `manifest.json` — PWA manifest
- `sw.js` — service worker (offline support)
- `icon-192.png` — app icon (192×192)
- `icon-512.png` — app icon (512×512)

---

## Deploy on GitHub Pages (FREE)

1. Go to https://github.com → **New repository**
2. Name it `brightsteps` → Public → **Create**
3. Click **"uploading an existing file"** → drag all 5 files above → **Commit**
4. Go to **Settings → Pages → Source → main branch → Save**
5. Your URL: `https://YOUR_USERNAME.github.io/brightsteps/`

### Install on Android
1. Open the URL in Chrome
2. Tap ⋮ → **"Add to Home screen"**

### Install on iPhone
1. Open the URL in Safari
2. Tap the Share button → **"Add to Home Screen"**

---

## What's new in this version

### New features
- 🎯 **Quiz mode** — tap "Quiz me!" to test knowledge; correct answers give +2 ⭐
- ⭐ **Star system** — stars saved between sessions (localStorage)
- 🔥 **Streak tracker** — daily streak shown in the header
- 📊 **Progress ring** — visual ring showing lesson completion %
- 🎉 **Confetti** — burst on lesson complete
- 🔊 **Text-to-speech** — "Say it!" button speaks each word
- 🍎 **More words** — 5–6 items per category (was 3)
- 🕐 **Live clock** — updates every minute

### Design improvements
- Richer gradient headers per role
- Glassmorphism splash screen with animated orb
- Bounce/pulse animations on cards
- Smooth progress bars (animated on enter)
- Toast notifications for actions
- Better bottom nav with active state colors

### GitHub icon fix
- Real `icon-192.png` and `icon-512.png` files included
- Canvas-generated icon also injected as iOS touch icon (belt & suspenders)
- Service worker updated to not fail on CORS font caching
