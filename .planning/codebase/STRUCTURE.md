# Directory Structure

**Analysis Date:** 2026-12-31

```text
smit-bhuva.github.io-main/
├── index.html                  # Single-page portfolio markup, SEO metadata, content, form (541 lines)
├── assets/
│   ├── css/
│   │   └── style.css           # Design tokens, dark/light themes, layout, components (779 lines)
│   ├── js/
│   │   └── script.js           # Client-side interactivity and Web3Forms submission (317 lines)
│   ├── files/
│   │   └── Smit_Resume.pdf     # Resume PDF (41.6 KB, currently unlinked)
│   └── images/
│       ├── Profile_Photo.png         # Hero portrait & OG/Twitter image (818 KB, used)
│       ├── avatar-1.ico              # Favicon (198 KB, used)
│       ├── CYP.png                   # Cumin Yield Prediction card (87 KB, used)
│       ├── Heatwave.png              # Heatwave Analysis card (409 KB, used)
│       ├── crop_profit.png           # Crop Profitability card (193 KB, used)
│       ├── cumin.png                 # Soil Nutrient Analysis card (165 KB, used)
│       ├── nocode.png                # Medicinal Plants ML card (127 KB, used)
│       ├── project-web-gis.png       # Web GIS card (839 KB, used)
│       ├── Soil-Loss-Classes.png     # Soil Erosion Mapping card (1,177 KB, used)
│       ├── EC.jpg                    # Soil Properties card (22 KB, used)
│       ├── click.jpeg                # Mobile Photography card (655 KB, used)
│       ├── Automation-Testing.png    # Unused (2.1 KB)
│       ├── Manual-Testing.png        # Unused (1.0 KB)
│       ├── data-science.png          # Unused (46 KB)
│       ├── iym.png                   # Unused (149 KB)
│       ├── icon-design.svg           # Unused (18 KB)
│       ├── icon-gis.svg              # Unused (2.3 KB)
│       └── icon-photo.svg            # Unused (8.0 KB)
├── .env.example                # Legacy env template (WEB3FORMS_ACCESS_KEY, TURNSTILE_SECRET_KEY)
├── .gitignore                  # Ignores .env, .env.* (!.env.example), node_modules/
├── DEPLOYMENT.md               # Static GitHub Pages & Web3Forms key rotation docs
├── TODO.md                     # Completed checklist for removing backend/Turnstile
├── package.json                # Empty dependencies ({}), no scripts
├── package-lock.json           # Lockfile from prior dependency removal
└── node_modules/               # Local directory (gitignored)
```

## Key File Roles

- **Content edits** (bio, experience, projects, skills, contact key): `index.html`.
- **Visual design / themes / breakpoints**: `assets/css/style.css`.
- **Interactions / form handling / filtering**: `assets/js/script.js`.
- **Deployment documentation**: `DEPLOYMENT.md`.
