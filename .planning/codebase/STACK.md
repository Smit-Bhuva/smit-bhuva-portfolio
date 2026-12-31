# Technology Stack

**Analysis Date:** 2026-12-31

## Core Runtime & Languages

- **HTML5** — Single-page semantic document (`index.html`, 541 lines) with JSON-LD `Person` schema and Open Graph / Twitter metadata.
- **CSS3** — Custom stylesheet (`assets/css/style.css`, 779 lines) using CSS custom properties, CSS Grid, Flexbox, `color-mix()`, `backdrop-filter`, `clamp()`, and media queries (`prefers-reduced-motion`, `700px`, `900px`, `1050px`).
- **JavaScript (ES6+, `'use strict'`)** — Vanilla DOM scripting (`assets/js/script.js`, 317 lines) loaded with `defer`. No bundler, transpiler, or framework.

## Package Management & Build

- `package.json` contains `{"dependencies": {}}` with no scripts, devDependencies, build step, or linter configured.
- `package-lock.json` (1,283 bytes) and `node_modules/` exist locally (ignored by `.gitignore`).
- No framework, bundler, CSS preprocessor, or static site generator is used.

## External Frontend Assets (CDN)

| Asset | Source | Loading | Purpose |
| --- | --- | --- | --- |
| Poppins (300, 400, 500, 600) | `https://fonts.googleapis.com` / `fonts.gstatic.com` | `<link rel="stylesheet">` with `preconnect` | Primary typeface |
| Ionicons `5.5.2` | `https://unpkg.com/ionicons@5.5.2/dist/ionicons/` | ES module + `nomodule` fallback scripts | UI, navigation, service, and contact icons |

## Hosting & Deployment

- Fully static site targeted at **GitHub Pages** (`https://smit-bhuva.github.io/`), documented in `DEPLOYMENT.md`.
- Also compatible with Netlify, Vercel (static), or Cloudflare Pages with zero build configuration or environment variables.

## Browser APIs Used

- `localStorage` — Theme preference (`theme`) and contact form cooldown timestamp (`contact_last_submit_at`).
- `fetch` + `FormData` — Direct client-side submission to Web3Forms.
- `history.replaceState` + `window.scrollTo({ behavior: 'smooth' })` — Back-to-top navigation.
- `window.matchMedia('(min-width: 900px)')` — Closing mobile nav drawer on narrow viewports only.
