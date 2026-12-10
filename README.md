# MB QUEST — Stage 2 prototype

This is the first installable-web-app prototype of MB QUEST.

## What's included
- Home dashboard with XP, accuracy and saved-block count
- Add study blocks by subject and covered topics
- Block Practice and mixed Incourse Challenge
- Add your own multiple-choice questions and explanations
- Immediate answer feedback and XP
- Progress history, export backup, and reset
- Offline caching after the app has been hosted securely and opened once

## Important limitations of this first prototype
- It is a local, single-device prototype. Data is stored in the browser on that device.
- It does not yet have accounts, cloud sync, multiplayer, leaderboards, AI-generated questions, or a full Anatomy/Physiology/Medical Biochemistry question bank.
- The built-in sample questions are only a small Upper Limb Bones sample.
- Practical Showdown currently requires questions you add that are labelled with practical/identification wording; image upload/recognition is a future feature.

## How to install on Android
A Progressive Web App needs to be served from an HTTPS website to enable installation and offline service-worker caching. Opening `index.html` directly from a downloaded ZIP will let you inspect the page in some browsers, but it will not provide the full installable/offline PWA behaviour.

1. Upload the contents of this folder to a static HTTPS host (for example, a GitHub Pages site or another static hosting provider).
2. Open the HTTPS site in Chrome on Android.
3. Use Chrome's menu → "Install app" or "Add to Home screen" (wording can vary).
4. Open MB QUEST from the home screen.

## Local testing
You can run a local static server from this folder with Python:
`python -m http.server 8000`
Then open `http://localhost:8000` on the same device/computer. For actual PWA installation, use HTTPS hosting.

## Files
- `index.html` — app interface
- `app.js` — game logic and local data
- `manifest.webmanifest` — install metadata
- `sw.js` — offline cache
- `icon.svg` — app icon
