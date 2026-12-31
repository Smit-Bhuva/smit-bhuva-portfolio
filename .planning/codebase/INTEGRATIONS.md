# External Integrations

**Analysis Date:** 2026-12-31

## Active Integrations

### Web3Forms (Contact Form)
- **Endpoint:** `POST https://api.web3forms.com/submit`
- **Form Markup:** `index.html:480-507` (`<form ... data-web3forms>`)
- **Submit Handler:** `assets/js/script.js:261-317`
- **Payload:** `FormData` containing `name`, `email`, `message`, hidden `subject` (`New portfolio message`), hidden `access_key` (`6b12563a-c69c-4923-ac9b-a1033947ef98`), and honeypot checkbox `botcheck`.
- **Client-side protections:**
  - Honeypot field (`[name="botcheck"]`) aborts submission if checked (`script.js:267-270`).
  - 20-second cooldown persisted in `localStorage` under `contact_last_submit_at` (`script.js:221`, `script.js:272-281`, `script.js:298`).
  - Disables submit button while request is in flight (`script.js:283-284`, `script.js:314`).
- **Notes:** The access key is intentionally embedded client-side for static hosting (documented in `DEPLOYMENT.md:9-15`). Previous serverless proxy files (`api/contact.js`, `contact.js`, `vercel.json`) and Turnstile integration were removed per `TODO.md`.

### Google Fonts
- **URL:** `https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600&display=swap`
- **Reference:** `index.html:58-60`

### Ionicons CDN (`unpkg.com`)
- **URLs:** `https://unpkg.com/ionicons@5.5.2/dist/ionicons/ionicons.esm.js` and `ionicons.js` (`nomodule`)
- **Reference:** `index.html:536-537`
- **Note:** Loaded without Subresource Integrity (`integrity`) attributes.

## External Links (Outbound Only)

- **GitHub profile / project repos:** `https://github.com/Smit-Bhuva/...` (8 project cards + JSON-LD `sameAs`)
- **LinkedIn profile:** `https://www.linkedin.com/in/smit-bhuva-a6349625a/` (hero, contact section, JSON-LD `sameAs`)
- **Instagram photography:** `https://www.instagram.com/_captures_by_smit_/` (photography project card)
- **Email (`mailto:`):** `smitpatel2745@gmail.com` (hero CTA and contact section)

## Inactive / Leftover Configuration

- `.env.example` lists `WEB3FORMS_ACCESS_KEY` and `TURNSTILE_SECRET_KEY`, neither of which is consumed by the current static site.
- `.planning/codebase/` previously had staged entries in git (see `CONCERNS.md`).
