# Avneet Singh — Cybersecurity Portfolio

A single-file, zero-build, responsive cybersecurity portfolio built with vanilla HTML, CSS, and JavaScript. Designed around a clean editorial dossier aesthetic (crisp white light mode + deep midnight-slate dark mode with cobalt accents) and authentic, recruiter-friendly interactivity.

## Files Included

- `index.html` — Complete standalone portfolio (HTML + CSS + JS + inline SVG favicon + embedded résumé PDF for offline/direct downloads).
- `Avneet_Singh_Resume.pdf` — Copy of your résumé PDF alongside `index.html`.

## What's Inside

- **Interactive Arch-style Shell (`avneet@archbox ~/portfolio`)**: Embedded in the hero and expandable into a full modal via `/` or `Ctrl+K` (`Cmd+K`). Shared command history, Tab autocomplete, quick-action chips, theme switching (`theme`), CV download (`download cv`), and links (`open github`, `open linkedin`, `open tryhackme`).
- **Interactive Incident Casebook**: Step-by-step replays of your 3 labs (`TeamCity CVE-2024-27198`, `Online Store Stored XSS`, `AWS Account CloudTrail/Splunk`) with Prev/Next/Auto-play/Reset, keyboard arrow navigation, MITRE ATT&CK technique tags, and an **Analyst view / Summary view** toggle.
- **Interactive Project Walkthroughs**:
  - *Threat Inspector*: 4-stage module stepper + offline CLI preview with verified NVD metadata (`CVE-2024-27198`, `CVE-2021-44228`, `CVE-2024-6387`).
  - *ML-Based Multi-Stage Attack Detection*: 4-stage ML pipeline stepper + conceptual behavioral signal profile toggle.
- **Experience Timeline**: CPSET (Chandigarh University) and Freelance Graphic Designer roles with verified responsibilities.
- **Competition Standings**: DEF CON 34 Noob Village CTF linear rank distribution graphic (`65th / 1,246`, top `5.2%`), TryHackMe (`Top 3%`), and SecLeaf Q4 CTF (`300th`, `1,400 pts`).
- **Skills & Evidence Map**: Category filters, live search, and cross-linked evidence showing which lab, project, or certification uses each skill.
- **Education & Full Certifications Ledger**: Filterable table combining credentials from both your résumé and LinkedIn PDFs (including HackerRank Problem Solving and Foundation of Project Management).
- **Contact & Utility**: Live Punjab IST clock, one-click email copy, click-to-reveal/copy phone number, résumé PDF download, light/dark mode toggle with `localStorage` persistence, and `@media print` stylesheet.

## Quick Deploy

1. **GitHub Pages (recommended)**:
   - Push `index.html` and `Avneet_Singh_Resume.pdf` to the root of a repository named `avnt06.github.io` (or any repo with **Settings → Pages → Deploy from branch: `main`**).
2. **Netlify / Cloudflare Pages / Vercel**:
   - Drag and drop this folder directly into the dashboard — no build command needed.
3. **Standalone Preview**:
   - Double-click `index.html` locally; the résumé PDF download works even offline because it is embedded directly in the file.

## Notes to Double-Check Before Publishing

- **Email mismatch in source PDFs**: Your résumé PDF lists `avneetsingh.cs06@gmail.com` (used in the site), while your LinkedIn PDF lists `avneetsingh2388@gmail.com`.
- **LinkedIn URL mismatch in source PDFs**: Your résumé text lists `linkedin.com/in/avneetsingh`, while your LinkedIn PDF and previous HTML draft list `linkedin.com/in/avneet-singh-042259353` (used in the site).
- **Certification date**: *Foundation of Project Management* appears on your LinkedIn PDF without a date, so it currently displays `Listed on LinkedIn`. Update it to the month/year issued if you have it handy.
- **Lab snippets & previews**: Incident log/packet snippets in the Casebook, the Threat Inspector CLI preview, and the ML conceptual signal chart are clearly labeled as illustrative/offline reconstructions so recruiters see accurate context. Replace them with sanitized screenshots or actual command outputs from your repos whenever you like.
