# Memeflix — Ready-to-Deploy Meme Shorts Site

This is a ready-to-deploy Vite + React project (TailwindCSS) made for your meme shorts page **Memeflix** (colorful & fun theme).

## What I included
- React + Vite app
- TailwindCSS configured
- Colorful, Instagram-style landing page with sample videos
- Submit form (demo alert) and merch placeholder
- `netlify.toml` and `vercel.json` for one-click deploy

## Quick start (locally)
1. Install dependencies:
```
npm install
```
2. Run dev server:
```
npm run dev
```
Open http://localhost:5173

## Deploy
### Netlify
1. Push this repo to GitHub.
2. Login to Netlify → New site → Import from GitHub → pick this repo.
3. Build command: `npm run build`, Publish directory: `dist`.
Netlify will auto-deploy.

### Vercel
1. Push this repo to GitHub.
2. Login to Vercel → Import Project → Select GitHub repo → Deploy.
Vercel detects Vite automatically.

## Notes
- Videos use placeholder public MP4s; replace `src` in `src/App.jsx` with your own hosted video URLs (YouTube direct links won't autoplay; use mp4 links or embed).
- If you want, I can:
  - Replace placeholder videos with real clips you upload
  - Create a GitHub repo and push this code for you (need GitHub access)
  - Provide a one-click Netlify deploy link (requires connecting to your GitHub)

Enjoy — Memeflix is ready to deploy!
