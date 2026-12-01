# OBITO ENDLESS RUNNER

A mobile-first 3D endless runner prototype built with Three.js and Vite.

**Branding:** OBITO ENDLESS RUNNER  
**Credit:** Developed By Binay x Obito (shown once on the home screen)

## Requirements
- Node.js 18+ (for local development/build)
- A modern browser with WebGL support

## Run locally
1. Extract the ZIP.
2. Open a terminal in this folder.
3. Run `npm install`
4. Run `npm run dev`
5. Open the local URL shown by Vite.

## Production build
Run:
```bash
npm install
npm run build
```
The static website is generated in `dist/`.

## Free hosting
Upload the contents of `dist/` to a static HTTPS host such as GitHub Pages or Cloudflare Pages. No paid API or API key is required for this version.

## Telegram Mini App preparation
This build is a browser game and is not yet connected to a Telegram bot. After hosting it over HTTPS:
1. Create/select a Telegram bot using @BotFather.
2. Configure its menu button to open the hosted HTTPS URL.
3. Test inside Telegram's in-app browser on Android.

No Telegram login or Bot API calls are required for the current single-player gameplay.

## Current prototype features
- Procedural Three.js city scene and three-lane road
- Original procedural 3D runner character
- Lane switching, jumping and sliding
- Barriers, crates and overhead gates
- Collectible coins
- Score and local best score
- Pause, restart and game-over screens
- Sound toggle using Web Audio API
- Touch and keyboard controls

## Notes
- Progress is stored locally in the browser/device using localStorage.
- No multiplayer, online leaderboard or cloud save is included.
- The game uses an online Google Fonts stylesheet for typography; if offline use is needed, replace it with system fonts.
- The project uses npm packages (Three.js and Vite), not paid APIs.
