# Project State

**Last Updated:** 2026-12-31
**Project:** `smit-bhuva.github.io`
**Milestone:** v1 — Portfolio Hardening, Content & QA

## Current Position

- **Active Phase:** Phase 4 complete (ready for Phase 5)
- **Next Action:** `/gsd-plan-phase 5` (Automated QA & CI — Playwright smoke tests + GitHub Actions workflow)
- **Progress:** 4 / 5 phases complete (15 / 18 requirements complete)

## Planning Artifacts

- [PROJECT.md](./PROJECT.md) — Vision, constraints, v1 scope, open questions
- [REQUIREMENTS.md](./REQUIREMENTS.md) — 18 traceable requirements across 5 phases
- [ROADMAP.md](./ROADMAP.md) — 5-phase execution plan and exit criteria
- [config.json](./config.json) — Balanced workflow, zero build step, no auto-commit
- [codebase/](./codebase/) — 7 brownfield codebase map documents
- [onboarding/SUMMARY.md](./onboarding/SUMMARY.md) — Onboarding index

## Locked Decisions

- Keep pure static HTML/CSS/JS with zero build step for GitHub Pages.
- Playwright allowed strictly as a `devDependency` for automated smoke tests/CI.
- Keep direct client-side Web3Forms contact form submission (no backend).
- Do not modify git index or create commits automatically (`git.touch_index: false`).

## Open Items for Upcoming Phases

- **Before Phase 2 (`HYG-02`):** Confirm whether `Manual-Testing.png` / `Automation-Testing.png` (or any other unused images) should be kept for Phase 3 project cards.
- **Before Phase 3 (`CNT-01`–`CNT-03`):** Gather exact repo URLs/descriptions for QA projects, any bio/skills edits, and confirm `assets/files/Smit_Resume.pdf` is current.

## Git Status Note

- `master` has no commits yet; `.planning/codebase/*.md` retain pre-existing `AD`/`AM` index state (left untouched per user preference).
