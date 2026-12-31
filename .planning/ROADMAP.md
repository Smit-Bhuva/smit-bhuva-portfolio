# Roadmap — v1 Milestone

**Goal:** Harden, update, optimize, and test Smit Bhuva's static portfolio while keeping zero build step on GitHub Pages.

## Phase Overview

| Phase | Name | Requirements | Status |
| --- | --- | --- | --- |
| 1 | Bug Fixes & UX Polish | FIX-01, FIX-02, FIX-03, FIX-04, FIX-05 | Complete |
| 2 | Security & Repository Hygiene | SEC-01, SEC-02, HYG-01, HYG-02 | Complete |
| 3 | Content Updates & Resume Integration | CNT-01, CNT-02, CNT-03 | Complete |
| 4 | Performance & SEO Optimization | PERF-01, PERF-02, SEO-01 | Complete |
| 5 | Automated QA & CI | QA-01, QA-02, QA-03 | Pending |

## Phase Details

### Phase 1: Bug Fixes & UX Polish
Fix concrete behavioral and accessibility bugs identified during codebase onboarding.
- **Deliverables:** Updated `assets/js/script.js`, `assets/css/style.css`, and empty-state markup in `index.html`.
- **Exit Criteria:** `Escape` only focuses filter trigger when open; dark default shows `sunny-outline`; anchor links clear sticky header; empty filter state renders cleanly; `Ctrl+S`/`Cmd+S` works normally.

### Phase 2: Security & Repository Hygiene
Eliminate DOM XSS risk, lock CDN integrity, and remove leftover backend/Turnstile/unused files.
- **Deliverables:** Safe DOM popup builder in `assets/js/script.js`; SRI attributes on Ionicons `<script>` tags; deleted `.env.example`, unused CSS selectors, and confirmed-unused assets in `assets/images/`.
- **Exit Criteria:** Zero `innerHTML` interpolation of dynamic strings; valid SRI hashes verified against CDN; no broken asset references.
- **Note:** Confirm which unused images (if any, such as `Manual-Testing.png` or `Automation-Testing.png`) should be kept for Phase 3 before deleting.

### Phase 3: Content Updates & Resume Integration
Bring portfolio content up to date with current QA role and resume.
- **Deliverables:** QA project card(s) for Manual Testing and/or Automation Testing (Playwright/BDD), refreshed bio/experience/skills copy, and Download Resume CTA linking `assets/files/Smit_Resume.pdf`.
- **Exit Criteria:** User-approved copy live in `index.html`; every filter option maps to real cards (or intentionally aligned); resume PDF link resolves cleanly.

### Phase 4: Performance & SEO Optimization
Reduce page weight, eliminate CLS on project thumbnails, and validate metadata.
- **Deliverables:** Compressed/WebP image assets (with social-friendly `og:image` fallback if needed), explicit `width`/`height` on project `<img>` tags, verified canonical/OG/Twitter/JSON-LD metadata.
- **Exit Criteria:** Significant reduction in total `assets/images/` size; no missing or stale metadata URLs; crisp visual parity in dark and light themes.

### Phase 5: Automated QA & CI
Add automated regression protection matching the static-site constraint and QA engineering focus.
- **Deliverables:** `package.json` with Playwright `devDependency` and test script, `tests/` Playwright smoke suite (covering Phase 1–4 behaviors with mocked Web3Forms), and `.github/workflows/ci.yml`.
- **Exit Criteria:** Local Playwright suite passes against a static server; CI workflow configured cleanly for push/PR checks.
