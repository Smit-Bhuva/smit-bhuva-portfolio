# Concerns & Technical Debt

**Analysis Date:** 2026-12-31

## Bugs & Functional Issues

1. **Global `Escape` handler steals focus** (`assets/js/script.js:206-211`)
   - Pressing `Escape` anywhere on the page unconditionally calls `projectFilterTrigger.focus()`, even when the project filter dropdown is already closed. Should guard on `!projectFilterList.hidden`.
2. **Theme toggle icon mismatch on first visit** (`index.html:86`, `assets/js/script.js:38-42`)
   - `<body data-theme="dark">` is default, yet the button renders `moon-outline` initially. `setTheme()` only runs when `localStorage.theme` already contains `'light'` or `'dark'`, so first-time visitors see a moon icon on dark mode instead of `sunny-outline`.
3. **Sticky header anchor scroll offset overridden** (`assets/css/style.css:46`, `assets/css/style.css:329`)
   - `html { scroll-padding-top: 64px; }` is effectively defeated for sections by `.section { scroll-margin-top: 0; }`, which can cause anchor jumps to tuck section headings underneath the sticky header.
4. **Empty project filter categories have no empty state** (`index.html:264-273`, `index.html:305-403`)
   - The filter dropdown exposes `Manual testing` and `Automation testing`, but all 9 project cards use `data-category` values of `data analysis`, `data science`, `gis analysis`, or `mobile photography`. Selecting either QA category hides all cards with no feedback message.
5. **Global `Ctrl+S` / `Cmd+S` blocked** (`assets/js/script.js:7-11`)
   - Interferes with standard browser shortcut expectations without providing a replacement save action or protecting proprietary code.

## Security & Supply Chain

1. **HTML interpolation in toast popup** (`assets/js/script.js:234-240`, `script.js:306-312`)
   - `setPopup()` builds markup with `popup.innerHTML`, interpolating `title` and `message`. In the error path, `message` includes `err.message` from `data.message` returned by the API response. Building elements with `textContent` eliminates DOM XSS risk.
2. **CDN scripts without SRI** (`index.html:536-537`)
   - Ionicons scripts from `unpkg.com` lack `integrity` and `crossorigin` attributes.
3. **Client-side Web3Forms key** (`index.html:482`, `DEPLOYMENT.md:9-15`)
   - Expected for static Web3Forms hosting (public key), though without server-side Turnstile spam protection depends on Web3Forms' built-in filtering, the `botcheck` honeypot, and bypassable `localStorage` cooldown.

## Performance & Asset Hygiene

1. **Large unoptimized images** in `assets/images/`:
   - `Soil-Loss-Classes.png` (1,177 KB)
   - `project-web-gis.png` (839 KB)
   - `Profile_Photo.png` (818 KB — loaded `eager`, also used as OG image)
   - `click.jpeg` (655 KB)
   - `Heatwave.png` (409 KB)
   - `avatar-1.ico` (198 KB)
   - Converting card thumbnails and portrait to compressed WebP/AVIF (and adding explicit `width`/`height` on project images) would substantially improve LCP and CLS.
2. **Unused assets on disk** (not referenced in `index.html`, `style.css`, or `script.js`):
   - `assets/images/`: `Automation-Testing.png`, `Manual-Testing.png`, `data-science.png`, `iym.png`, `icon-design.svg`, `icon-gis.svg`, `icon-photo.svg`
   - `assets/files/`: `Smit_Resume.pdf` (41.6 KB — could be linked as a Download Resume CTA or removed if outdated)
3. **Legacy backend/Turnstile leftovers:**
   - `.env.example` still lists `WEB3FORMS_ACCESS_KEY` and `TURNSTILE_SECRET_KEY`.
   - `assets/css/style.css:670-674` contains unused `.fineprint` and `.turnstile-wrap` selectors.
   - `package.json` is empty (`{"dependencies": {}}`) alongside `package-lock.json` and `node_modules/`.
4. **Inconsistent CSS selector spacing / duplicate rules:**
   - `.section` is declared twice back-to-back (`assets/css/style.css:328-329`).

## Repository & Git State

- `master` branch currently has **no commits yet**.
- Seven `.planning/codebase/*.md` files appear as `AD` (staged-added then deleted) in `git status`. Left untouched during onboarding.
- No automated tests, linters, or CI workflows exist (see `TESTING.md`).
