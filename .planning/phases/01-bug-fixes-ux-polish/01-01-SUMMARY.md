---
phase: 01-bug-fixes-ux-polish
plan: 01
status: complete
completed_at: 2026-12-31
requirements_completed:
  - FIX-01
  - FIX-02
  - FIX-03
  - FIX-04
  - FIX-05
files_modified:
  - index.html
  - assets/css/style.css
  - assets/js/script.js
commits_created: false
---

# Phase 1 Summary — Bug Fixes & UX Polish (`01-01`)

All five Phase 1 requirements (`FIX-01`–`FIX-05`) are implemented and verified end-to-end with zero console errors, zero build step, zero new dependencies, and no git index/commit modifications (`git.touch_index: false`, `auto_commit: false`).

## Changes Made

1. **`FIX-01` — Guarded document `Escape` listener** ([assets/js/script.js](../../../assets/js/script.js))
   - Changed the document-level `keydown` listener condition from `if (e.key === 'Escape')` to `if (e.key === 'Escape' && !projectFilterList.hidden)`.
   - Prevents `Escape` from stealing focus to `[data-project-filter-trigger]` when the dropdown is closed, while keeping Escape-to-close + focus return working when open (both from an option and directly from the trigger).

2. **`FIX-02` — Aligned initial dark-theme toggle icon** ([index.html](../../../index.html))
   - Updated the initial `<ion-icon>` inside `[data-theme-toggle]` from `name="moon-outline"` to `name="sunny-outline"` to match `<body data-theme="dark">` and `setTheme('dark')` before deferred `script.js` runs.
   - Kept `localStorage.theme` persistence and light-mode `'moon-outline'` switching intact.

3. **`FIX-03` — Sticky-header anchor scroll clearance** ([assets/css/style.css](../../../assets/css/style.css))
   - Confirmed already resolved in live CSS (`html { scroll-padding-top: 76px; }` and a single `.section { scroll-margin-top: 12px; }` rule with no duplicate rule or `scroll-margin-top: 0;` override).
   - Verified in headless Chrome across all five nav links (`#about`, `#experience`, `#projects`, `#skills`, `#contact`) at both desktop and mobile viewports — no CSS churn needed.

4. **`FIX-04` — Accessible empty state for zero-match project filters** ([index.html](../../../index.html), [assets/css/style.css](../../../assets/css/style.css), [assets/js/script.js](../../../assets/js/script.js))
   - Added `<p class="project-empty card" data-project-empty role="status" aria-live="polite" hidden>No matching projects found for this category yet.</p>` immediately after `[data-project-grid]`.
   - Added `.project-empty` styling using existing design tokens and `.project-empty[hidden] { display: none !important; }`.
   - Tracked `visibleCount` inside `applyProjectFilter()` and toggled `projectEmpty.hidden = visibleCount > 0;` without `innerHTML` interpolation.

5. **`FIX-05` — Removed global `Ctrl+S` / `Cmd+S` blocker** ([assets/js/script.js](../../../assets/js/script.js))
   - Deleted the save-shortcut blocking comment and `keydown` listener so native browser Save shortcuts work normally.

## Verification Results

### Static & Syntax Checks (PowerShell 5.1 + Node)
- `node --check assets/js/script.js` → exit `0`
- `htmlOk=True cssHidden=1 jsEmpty=1 jsGuard=1 saveBlocker=0 sunny=1 moon=0 secRules=1 scrollPad=1 zeroMargin=0 navAnchors=5` → `ALL_STATIC_CHECKS_PASS`

### Live Headless Chrome Verification (Desktop `1280x800` & Mobile `390x844`)
- Verified via local static HTTP server + Chrome DevTools Protocol (`exceptions: []`, `consoleErrors: []`):
  - **`FIX-01`:** `Escape` while closed kept focus on `.brand` (`notTriggerAfterClosedEsc: true`); `Escape` while open closed the dropdown and returned focus to trigger (`open1/closed1/open2/closed2: true`).
  - **`FIX-02`:** Fresh load (cleared `localStorage.theme`) rendered `data-theme="dark"` / `sunny-outline`; toggle switched to `light` / `moon-outline` and persisted across reload; toggling back restored `dark` / `sunny-outline`.
  - **`FIX-03`:** Every nav anchor cleared `.site-header` (`bottom: 65px`):
    - Desktop (`#about`, `#experience`, `#projects`, `#skills`, `#contact`): `sectionTop: 88px` (+23px), `h2Top: 148px` (+83px clearance).
    - Mobile (`#about`, `#experience`, `#projects`, `#skills`, `#contact`): drawer opened & closed cleanly, `sectionTop: 88px` (+23px), `h2Top: 120px` (+55px clearance).
  - **`FIX-04`:** `all` → 2 visible / empty hidden; `manual testing` → 1 visible / empty hidden; `automation testing` → 1 visible / empty hidden; simulated zero-match → 0 visible, `emptyHidden: false`, `display: block`, `role="status"`, `aria-live="polite"`; keyboard navigation (`ArrowDown`, `End`, `Home`, `Enter`) restored 2 cards and hid empty state.
  - **`FIX-05`:** Synthetic `Ctrl+S` and `Cmd+S` `keydown` events reported `ctrlPrevented: false` and `metaPrevented: false`.

> Note: Interactive `browser` subagent could not attach because Chrome remote debugging (`DevToolsActivePort`) was not enabled in the user's running browser profile; verification was completed against an isolated headless Chrome instance via CDP with identical checks and zero changes to the user's Chrome profile.

## Out-of-Scope Notes (Preserved for Later Phases)
- Phase 2 items (`clearPopup()` `innerHTML = ''` cleanup, Ionicons SRI hashes, `.env.example`, unused CSS/images) were left untouched.
