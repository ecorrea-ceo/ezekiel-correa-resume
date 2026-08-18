# Ezekiel Correa — Portfolio Resume

## 🌟 Overview
This repository hosts the **interactive, secure, multi-tab portfolio resume** for **Ezekiel Correa**,
an IT professional specializing in **network administration**, **AI automation**, and **systems support**.

## 🌐 Live Preview
> https://ecorrea-ceo.github.io/ezekiel-correa-resume/#summary

---

## 💻 Featured Projects
- **Hermes — Personal AI Ops Platform**: Multi-agent AI system running on a personal Linux workstation, with Discord and Telegram messaging, persistent Obsidian memory, modular skills, scheduled agents, and LLM API integrations.
- **Security+ Flashcards Dashboard**: Interactive study dashboard with flashcard flipping, review tracking, and chapter-based filtering.
- **Reports Dashboard**: Centralized reporting dashboard for operational visibility, quick filtering, and export-friendly views.

---

## 💻 Features
- **Multi-tab navigation** (Home · Experience · Education · Tech & Skills · Projects)
- **Neon hexagonal photo frame** with pulsing glow
- **Responsive design** for desktop and mobile
- **Dark / Light mode** with local preference storage
- **Downloadable résumé PDF** and certification PDF previews
- Fully static, no build step, no third-party scripts or fonts

---

## 🔒 Security
- **Strict Content Security Policy (CSP)** — `default-src 'self'` with every directive scoped to the
  same origin; no third-party CDNs are loaded (fonts, icons, and PDFs are all self-hosted).
- **No inline JavaScript or inline styles** — all logic in `script.js`, all styling in `styles.css`.
- Uses `textContent`/DOM APIs for safe rendering (prevents XSS).
- Certificate and résumé PDFs render in `sandbox=""` iframes.
- `Permissions-Policy` and `Referrer-Policy` restrict browser feature access and referrer leakage.
- [`.well-known/security.txt`](.well-known/security.txt) publishes a responsible-disclosure contact.
- Dependabot (GitHub Actions ecosystem) + CodeQL scanning enabled in CI.
- No personal phone number or other sensitive contact details are published on the public site.

---

## 🧩 File Structure
```
index.html
styles.css
script.js
assets/
  profile.jpeg
  resume/Ezekiel-Correa-Resume.pdf
  certifications/*.pdf
  icons/comptia.svg
.well-known/security.txt
.github/workflows/codeql.yml
.github/dependabot.yml
```
