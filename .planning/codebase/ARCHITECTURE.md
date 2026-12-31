# Architecture

**Analysis Date:** 2026-12-31

## Pattern

**Static Single-Page Application (no build, no backend)** served directly from `index.html` with progressive interactive enhancements in `assets/js/script.js` and theming/layout in `assets/css/style.css`.

```text
Browser
  ├─ index.html              (semantic markup, SEO/JSON-LD, content, project cards, contact form)
  ├─ assets/css/style.css    (CSS tokens, dark/light themes, responsive grid, components)
  ├─ assets/js/script.js     (nav toggle, theme persistence, filter dropdown, Web3Forms submit)
  └─ External services
       ├─ fonts.googleapis.com / fonts.gstatic.com (Poppins)
       ├─ unpkg.com (Ionicons 5.5.2)
       └─ api.web3forms.com/submit (POST FormData contact submission)
```

## Page Sections (`index.html`)

| Section / Landmark | ID | Purpose |
| --- | --- | --- |
| Sticky Header | `#top` | Brand mark, responsive nav links, theme toggle |
| Hero | *(none)* | Profile portrait card, intro, CTAs, location metadata |
| About | `#about` | Bio narrative and 6-item "What I'm doing" service grid |
| Experience & Education | `#experience` | Dual-column timelines for Zeus Learning & academic history |
| Projects | `#projects` | Accessible custom category filter dropdown + 9 project cards |
| Skills | `#skills` | Flex-wrap chip list (12 skills) |
| Contact | `#contact` | Direct contact details + Web3Forms quick-message form |
| Footer | *(none)* | Dynamic copyright year + floating back-to-top button |

## Client-Side Modules (`assets/js/script.js`)

All logic lives in a single top-level `'use strict'` script with `$` / `$$` DOM query helpers (`script.js:3-4`) bound via `data-*` attributes:

1. **Save shortcut blocker** (`script.js:7-11`): Prevents default on `Ctrl+S` / `Cmd+S`.
2. **Mobile nav drawer** (`script.js:14-30`): Toggles `.is-open` and `aria-expanded` on `[data-nav-links]`, auto-closing on link click below `900px`.
3. **Theme manager** (`script.js:33-49`): Persists `light` / `dark` in `localStorage.theme`, updates `body[data-theme]`, swaps Ionicon name.
4. **Footer year** (`script.js:52-53`): Sets `[data-year]` to `new Date().getFullYear()`.
5. **Back-to-top button** (`script.js:56-71`): Shows `[data-to-top]` after `window.scrollY > 10` using a passive scroll listener.
6. **Custom project filter** (`script.js:74-214`): Keyboard-accessible dropdown (`ArrowDown`, `ArrowUp`, `Home`, `End`, `Enter`, `Space`, `Escape`) toggling `hidden` on `.project-card[data-category]`.
7. **Web3Forms submission & toast popup** (`script.js:217-317`): Validates honeypot and 20s cooldown, POSTs `FormData` to Web3Forms, displays auto-hiding (5s) `[data-form-popup]` feedback banner.

## State Management

- **DOM state:** `body[data-theme]`, `.is-open` classes, `hidden` attributes, `aria-expanded`, `aria-pressed`.
- **Persisted browser state:** `localStorage.theme` and `localStorage.contact_last_submit_at`.
- **In-memory state:** `popupHideTimer` timeout handle.
