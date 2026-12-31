# Testing & Verification

**Analysis Date:** 2026-12-31

## Current Test Setup

- **Automated unit/integration/E2E tests:** None configured.
- **Test runner / scripts:** None (`package.json` contains only `{"dependencies": {}}`).
- **Linters / validators / CI:** No GitHub Actions workflows, ESLint, HTMLHint, or Stylelint configs found in the repo.

## Manual Verification Areas

When making changes to this site, verify manually in a browser (ideally serving over HTTP, e.g., local static server, rather than `file://`):

1. **Navigation:** Desktop inline links and mobile drawer toggle (`< 900px`), `aria-expanded` state, auto-close on link click, skip-link focus visibility.
2. **Theme toggle:** Dark default, toggle to light and back, icon updates properly, preference persists across reload via `localStorage.theme`.
3. **Projects filter:** Mouse click, outside-click dismissal, and keyboard navigation (`ArrowDown`, `ArrowUp`, `Home`, `End`, `Enter`, `Space`, `Escape`). Check `Manual testing` and `Automation testing` filter selections.
4. **Contact form:** Required field validation, honeypot (`botcheck`), Web3Forms `POST` success/error toast popup, 20-second cooldown (`contact_last_submit_at`), disabled submit state during request.
5. **Responsive & motion:** Layouts at `< 700px`, `700–899px`, `900–1049px`, `≥ 1050px`, and `prefers-reduced-motion: reduce`.
6. **Back-to-top button:** Hidden at top, visible after `scrollY > 10`, smooth-scrolls to top.
7. **Anchor scroll offset:** Clicking `#about`, `#experience`, `#projects`, `#skills`, `#contact` clears the sticky header.
8. **Console & network:** No JS errors, broken image paths, or missing CDN resources.

## Recommended Future Additions

- Lightweight **Playwright** smoke test suite (aligns directly with the author's Playwright/BDD QA background) covering navigation, theme persistence, filter dropdown keyboard accessibility, and mocked Web3Forms submission.
- HTML validation and Lighthouse / axe accessibility check via GitHub Actions on PRs.
