# AGENTS.md — Sean Leung Portfolio Guidelines & Maintenance SOP

Permanent brand guidelines and operating rules for maintaining `seanlkc.github.io`.

## Communication Language

- Always reply and explain changes to Sean in natural Hong Kong Traditional Chinese (Cantonese), in a warm, concise, peer-like tone (avoid Mainland Chinese phrasing, Taiwanese phrasing, or stiff formal/AI-sounding prose).
- Keep all website copy, HTML/CSS/JS code, filenames, and Git commit messages in crisp, natural English.

## 1. Visual & Technical Guardrails

- **Dark Cinema Aesthetic**: Preserve the existing editorial design system — `--bg-cinema` (`#0A0A0B`), `--bg-elevated` (`#121215`), `--accent` (`#F2DC00`), `--text-primary` (`#F3F2EE`), typography (`Instrument Serif`, `Inter`, `Newsreader`), and subtle film grain overlay.
- **Lightweight Static Stack**: Keep the site static HTML/CSS/JS in `index.html` unless explicitly asked to introduce a build tool or framework. Never add generic AI template styling or gratuitous animations.
- **Dynamic Footer Year**: Keep the footer copyright year dynamically rendered via JavaScript (`new Date().getFullYear()` inside `#copyright-year` with fallback text).

## 2. Portfolio Curation & Media Rules

- **Curated Selection & Auto-Numbering**: Maintain a tight, curated selection (typically ~13 works; updates usually swap in a new work and remove an older one). Display numbers (`"01"`, `"02"`, ...) are derived automatically from array order in `WORKS` — never hardcode display numbers.
- **Local Descriptive Images**: Store all images locally in `./images/` using permanent, descriptive lowercase slugs (e.g., `brand-campaign.jpg` — never numbered `case-XX` filenames) with `loading="lazy"`. Never inline Base64 images or rely on external image hosts such as Imgur. When removing a work, delete its unused cover image from `images/`.
- **Video & Press Modals**:
  - **Google Drive film links**: On desktop (`window.innerWidth >= 768` and non-coarse pointer), clicking a thumbnail or `Watch Film` button opens the `#video-modal` Dark Cinema lightbox (`/preview` iframe). On mobile/touch screens (`< 768px` or `pointer: coarse`), clicks open `work.url` directly in a new tab to avoid Google Drive's mobile iframe UI bug.
  - **Press / OOH case studies**: Keep `#press-modal` intact for in-page press archive entries (e.g., INDICAID).

## 3. Copywriting Tone (Copy-based Creative Director)

- **Tight Editorial Copy**: Keep campaign titles crisp and descriptions to 1–2 tight, understated sentences (~15–25 words) matching the rhythm and clarity of existing entries in `WORKS`.
- **Banned Clichés**: Never use AI clichés or corporate buzzwords (e.g., "elevate", "seamlessly", "groundbreaking", "testament", "delve", "synergy").

## 4. Verification & Git Hygiene

- **Browser Verification**: Always verify edits in the browser preview on both desktop and mobile viewports with zero broken images and zero console errors.
- **Clean Server Shutdown**: Always stop any temporary local preview server before committing and pushing.
