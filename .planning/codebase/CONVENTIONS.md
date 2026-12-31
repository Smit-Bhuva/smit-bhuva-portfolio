# Coding Conventions

**Analysis Date:** 2026-12-31

## HTML (`index.html`)

- **Semantic structure:** Uses `<header>`, `<nav>`, `<main>`, `<section>`, `<figure>`, `<dl>`, `<ol>`, `<footer>`, and a `.skip-link` to `#main`.
- **JS hooks:** Uses `data-*` attributes instead of coupling JS to styling classes (`data-nav-toggle`, `data-nav-links`, `data-theme-toggle`, `data-project-filter-root`, `data-project-filter-trigger`, `data-project-filter-list`, `data-project-grid`, `data-web3forms`, `data-form-popup`, `data-year`, `data-to-top`).
- **Accessibility:** Includes `aria-label`, `aria-controls`, `aria-expanded`, `aria-haspopup`, `aria-pressed`, `aria-live="polite"`, `role="status"`, `aria-hidden="true"` on decorative icons, and `.sr-only` labels.
- **External links:** Consistently use `target="_blank" rel="noopener noreferrer"`.
- **Images:** Hero portrait uses `loading="eager"` with explicit `width`/`height`; project card images use `loading="lazy"`.
- **Formatting:** 2-space indentation, double quotes, section banner comments (`<!-- - favicon -->`).

## CSS (`assets/css/style.css`)

- **Theming:** Custom properties defined on `:root` (dark default) and overridden on `body[data-theme="light"]`.
- **Color derivation:** Uses `color-mix(in srgb, ...)` heavily for translucent surfaces, borders, and accent tints.
- **Naming:** Flat semantic / component-oriented kebab-case classes (`.hero-grid`, `.project-card`, `.filter-menu`, `.form-popup`) with `.is-*` state modifiers (`.is-open`, `.is-active`, `.is-visible`, `.is-success`, `.is-error`).
- **Responsive strategy:** Mobile-first base styles with breakpoints at `700px` (2-col projects), `900px` (desktop nav, 2-col hero/grids), and `1050px` (3-col projects), plus `max-width: 899.98px` overrides for the mobile drawer and toolbar.
- **Motion:** Respects `@media (prefers-reduced-motion: reduce)`.
- **Visibility:** Uses the HTML `hidden` attribute paired with `[hidden] { display: none !important; }` on `.filter-menu`, `.project-card`, and `.form-popup`.

## JavaScript (`assets/js/script.js`)

- **Mode & style:** `'use strict'`, ES6 arrow functions, `const` by default, semicolons, single quotes, 2-space indentation.
- **Helpers:** Lightweight `$` (`querySelector`) and `$$` (`Array.from(querySelectorAll)`) helpers at top of file.
- **Defensive guards:** Checks element existence (`if (navToggle && navLinks)`) before attaching listeners and uses optional chaining (`themeToggle?.querySelector(...)`, `botcheck?.checked`).
- **Comments:** Short section comments separate each feature block.
- **No linting/formatting tools** (no ESLint, Prettier, or Stylelint config present).
