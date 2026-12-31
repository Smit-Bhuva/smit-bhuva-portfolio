# Smit Bhuva Portfolio (`smit-bhuva.github.io`)

## Vision & Purpose

A fast, accessible, zero-build static portfolio site hosted on GitHub Pages showcasing Smit Bhuva's work as a Quality Engineer (Manual Testing and Playwright/TypeScript UI Test Automation), with a direct client-side Web3Forms contact form.

## Context (Brownfield)

- **Existing codebase mapped in:** `.planning/codebase/` (7 documents, onboarded 2026-12-31)
- **Prior milestone completed:** Removed Vercel serverless backend and Turnstile proxy; switched to direct Web3Forms submission (`TODO.md`, `DEPLOYMENT.md`).
- **Live URL:** `https://smit-bhuva.github.io/`

## Core Value

Deliver a polished, trustworthy, high-performing portfolio that demonstrates QA engineering rigor (clean accessibility, strong security hygiene, fast loads, and real Playwright automated smoke tests) while remaining trivial to host on GitHub Pages with no build step.

## Constraints & Decisions

- **Pure static hosting:** Keep `index.html`, `assets/css/style.css`, and `assets/js/script.js` runnable directly on GitHub Pages with zero build step or runtime bundler.
- **Test tooling only in npm:** `package.json` may add Playwright (and optional validators) solely as `devDependencies` for testing/CI — production stays 100% static.
- **Client-side Web3Forms:** Keep the existing direct Web3Forms integration documented in `DEPLOYMENT.md` (no backend reintroduced).
- **Git handling:** Do not stage or commit automatically (`git.touch_index: false`).

## Scope — v1 Milestone (Portfolio Hardening, Content & QA)

1. Bug fixes & UX polish (keyboard focus, theme icon, anchor offset, empty filter state, shortcut behavior)
2. Security & repository hygiene (safe toast DOM updates, CDN SRI, remove legacy Turnstile/`.env`/unused assets)
3. Content updates (QA/Playwright project entries, bio/skills/experience refresh, resume PDF link)
4. Performance & SEO optimization (image compression to WebP, explicit dimensions, metadata verification)
5. Automated QA & CI (Playwright smoke test suite + GitHub Actions workflow)

## Out of Scope for v1

- Introducing a frontend framework (React/Next/Astro) or CSS/JS bundler (Vite)
- Reintroducing a backend API or serverless function
- Redesigning the visual brand/palette from scratch
- Managing git commits automatically

## Key Risks & Open Questions

- **Content confirmation:** Exact copy and repo URLs for the new Manual Testing / Playwright Automation project cards, any bio/skills edits, and whether `assets/files/Smit_Resume.pdf` is up to date need user input before Phase 3 execution.
- **Unused assets:** Confirm whether `Automation-Testing.png`, `Manual-Testing.png`, or other unreferenced images in `assets/images/` should be reused for Phase 3 cards before deleting in Phase 2.
- **OG image compatibility:** Keep a PNG/JPEG `og:image` URL if social scrapers need fallback compatibility alongside WebP on-page images.
