# Requirements — v1 Milestone

**Milestone:** Portfolio Hardening, Content & QA
**Source:** `.planning/codebase/CONCERNS.md`, `.planning/codebase/TESTING.md`, user scoping (2026-12-31)

## Phase 1: Bug Fixes & UX Polish

- [x] **FIX-01**: Global `Escape` listener in `assets/js/script.js` only closes the filter menu and returns focus to `projectFilterTrigger` when the dropdown is open.
- [x] **FIX-02**: Theme toggle icon accurately reflects the active theme on first visit (dark default shows `sunny-outline`; light shows `moon-outline`) both with and without `localStorage.theme`.
- [x] **FIX-03**: Clicking header navigation links (`#about`, `#experience`, `#projects`, `#skills`, `#contact`) scrolls cleanly below the sticky header (remove `.section { scroll-margin-top: 0; }` override and duplicate `.section` rule in `assets/css/style.css`).
- [x] **FIX-04**: Selecting a project filter with zero matching cards displays an accessible empty-state message (`aria-live="polite"`) rather than a blank grid.
- [x] **FIX-05**: Global `Ctrl+S` / `Cmd+S` blocker in `assets/js/script.js` is removed so standard browser shortcuts work normally.

## Phase 2: Security & Repository Hygiene

- [x] **SEC-01**: `setPopup()` in `assets/js/script.js` creates DOM nodes with `textContent` instead of interpolating `title`/`message` (including API error responses) into `popup.innerHTML`.
- [x] **SEC-02**: External Ionicons `<script>` tags in `index.html` include verified Subresource Integrity (`integrity`) and `crossorigin="anonymous"` attributes.
- [x] **HYG-01**: Legacy backend/Turnstile artifacts are removed (`.env.example`, unused `.turnstile-wrap` and `.fineprint` CSS selectors in `assets/css/style.css`).
- [x] **HYG-02**: Unused image files in `assets/images/` are removed (preserving any explicitly earmarked for Phase 3 project cards).

## Phase 3: Content Updates & Resume Integration

- [x] **CNT-01**: Projects section includes real QA project card(s) covering `manual testing` and `automation testing` (Playwright/BDD), or filter options are aligned with published cards.
- [x] **CNT-02**: Hero, About, Experience, and Skills copy are reviewed and refreshed where requested by the user.
- [x] **CNT-03**: `assets/files/Smit_Resume.pdf` (confirmed current) is linked from an accessible Download Resume CTA in the Hero or Contact section.

## Phase 4: Performance & SEO Optimization

- [x] **PERF-01**: Heavy images (`Soil-Loss-Classes.png`, `project-web-gis.png`, `Profile_Photo.png`, `click.jpeg`, `Heatwave.png`, and oversized thumbnails/favicon) are compressed/converted to optimized formats (e.g., WebP with PNG/JPEG OG fallback as needed), cutting total image payload significantly.
- [x] **PERF-02**: Project card `<img>` elements include explicit `width` and `height` attributes (or matching aspect-ratio reservations) to prevent layout shift (CLS).
- [x] **SEO-01**: Canonical URL, Open Graph, Twitter Card, and JSON-LD `Person` metadata match current copy, resume/links, and final image paths.

## Phase 5: Automated QA & CI

- [ ] **QA-01**: Playwright is installed as a `devDependency` in `package.json` with a `test` script; no build step or runtime dependencies are added to the published site.
- [ ] **QA-02**: Automated Playwright smoke tests verify: mobile/desktop nav drawer, theme toggle + `localStorage` persistence, project filter mouse & keyboard navigation (`ArrowDown`/`Up`, `Home`/`End`, `Enter`/`Space`, `Escape` focus guard), anchor scroll offset, and mocked Web3Forms submission (success, API error safely escaped, cooldown, honeypot).
- [ ] **QA-03**: GitHub Actions workflow runs the Playwright smoke test suite on pushes and pull requests to the default branch.

## Traceability

| Requirement | Phase | Verification |
| --- | --- | --- |
| FIX-01 – FIX-05 | Phase 1 | Manual check + Phase 5 Playwright assertions |
| SEC-01 – SEC-02, HYG-01 – HYG-02 | Phase 2 | Code review, SRI hash check, broken-asset check |
| CNT-01 – CNT-03 | Phase 3 | User copy approval + link/PDF check |
| PERF-01 – PERF-02, SEO-01 | Phase 4 | Byte-size diff, CLS/Lighthouse check, meta tag audit |
| QA-01 – QA-03 | Phase 5 | `npm test` pass + workflow YAML check |
