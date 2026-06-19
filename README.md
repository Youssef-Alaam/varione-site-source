# VariOne — Website

Source for the VariOne interactive site. VariOne is a friendly ESP32-S3 cyber-awareness
handheld (CIC New Cairo graduation project) that makes invisible wireless signals visible.

**Live:** https://varione.ai

## Stack
React + TypeScript + Vite.

## Run locally
```bash
npm install
npm run dev       # dev server (http://localhost:5173)
npm run preview   # serves the production build — use this to view the /vemo companion,
                  # which does NOT load under `npm run dev` (Vite dev SPA-fallback quirk)
npm run build     # production build -> dist/
```

## Structure
- `src/components/` — Hero, MeetVariOne (Section 2), Simulator (Section 3), ContactModal, DebriefModal, etc.
- `src/device/content.ts` — the simulator's device menu tree, demos, and AI-style debriefs.
- `public/` — assets (hero video, fonts, logo) and `public/vemo/` (the Vemo's Academy companion app, served at `/vemo`).

## Deploy
The built site is deployed to Vercel (→ varione.ai). The contact form delivers via
Web3Forms; the access key in `ContactModal.tsx` is a public client-side key (safe to expose).

