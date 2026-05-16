# FixLive PWA — Deploy Guide

## Files in this folder
- `index.html` — the full app (all 5 screens)
- `manifest.json` — makes it installable as an app
- `sw.js` — service worker for offline support
- `README.md` — this file

---

## Option A — Netlify (Fastest, 60 seconds)

1. Go to https://netlify.com and sign up free
2. Drag the entire `fixlive-pwa` folder onto the Netlify dashboard
3. Netlify gives you a live URL like `https://fixlive-abc123.netlify.app`
4. Open that URL on your Android phone in Chrome
5. Chrome shows "Add to Home Screen" banner — tap it
6. FixLive installs like a real app ✅

---

## Option B — GitHub Pages (Also free)

1. Go to https://github.com and create a free account
2. Create a new repository called `fixlive`
3. Upload all 3 files (index.html, manifest.json, sw.js)
4. Go to Settings → Pages → set source to `main` branch
5. Your URL: `https://yourusername.github.io/fixlive`
6. Open on Android → Add to Home Screen ✅

---

## Option C — Vercel

1. Go to https://vercel.com → sign up free
2. Click "Add New Project" → "Browse" → upload the folder
3. Deploy → get URL → open on phone ✅

---

## Installing on Android (Chrome)

1. Open the URL in Chrome on Android
2. Tap the 3-dot menu (top right)
3. Tap "Add to Home Screen"
4. Tap "Add"
5. The app appears on your home screen with its own icon

## Installing on iPhone (Safari)

1. Open the URL in Safari
2. Tap the Share button (box with arrow)
3. Tap "Add to Home Screen"
4. Tap "Add"

---

## What works in the prototype

- Home screen with expert search, categories, emergency help
- Expert profiles with ratings and reviews  
- Video call screen with live timer and billing counter
- Booking screen with calendar, time slots, cost calculator
- Expert earnings dashboard with session history
- Availability toggle
- All navigation between screens
- Interactive elements (category chips, time slots, mute button)
- Offline support via service worker

---

Built with FixLive · Powered by FixLive design system
