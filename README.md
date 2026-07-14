# Divyakart

A spiritual services marketplace demo site — built with React + Vite.

## Setup

```bash
npm install
```

## Run locally (dev server, hot reload)

```bash
npm run dev
```

Then open the URL it prints (usually `http://localhost:5173`).

> **Before the login page works**, you need a free Firebase project — see
> [`FIREBASE_SETUP.md`](./FIREBASE_SETUP.md) for the 5-minute setup. Without
> it, sign-up/sign-in will show a connection error.

## Build for production

```bash
npm run build
npm run preview   # serve the production build locally to double-check it
```

The build output lands in `dist/` — deploy that folder to any static host
(Vercel, Netlify, GitHub Pages, S3, your own server, etc.).

## Project structure

```
divyakart/
├── index.html          Vite's HTML entry point
├── package.json        dependencies + scripts
├── vite.config.js       Vite + React plugin config
└── src/
    ├── main.jsx         mounts <App /> into #root
    └── App.jsx          the entire site (single component)
```

## About the images

- 4 images (Kedarnath Dham, Ganga Aarti, the hero backdrop, the priest
  profile banner) are embedded directly in `App.jsx` as base64 data —
  these always render, with zero network dependency.
- 4 images (Gopuram Temples, Mussoorie Hills, Lord Ganesha, Maa Durga)
  are loaded from Wikimedia Commons URLs. They require a normal internet
  connection to load — which any real deployment or local dev server has.
  Each has an `onError` fallback to a small inline SVG placeholder in case
  one of those specific URLs is ever blocked or moved.

## Packaging as a mobile app

See [`MOBILE_APP.md`](./MOBILE_APP.md) for the full guide to wrapping this
site into an installable Android/iOS app with Capacitor — including setup
steps, costs, and an honest note on App Store review risk for "wrapped
website" apps.

## Dependencies

- **react** / **react-dom** — UI framework
- **lucide-react** — icon set used throughout the site
- **recharts** — charts on the Priest and Admin dashboards
- **vite** / **@vitejs/plugin-react** — dev server & build tooling
