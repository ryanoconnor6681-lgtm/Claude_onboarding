# Claude Onboarding — A Primer for a Former Colleague

A tabbed HTML primer on how Claude actually works in 2026 — surfaces, projects, skills, MCP, and the systems thinking around it. Built by Ryan O'Connor for a former RedPeg colleague who's been a ChatGPT user since 2023 and is catching up to Claude.

## What's here

- `index.html` — the primer itself. Self-contained, single file, ten tabs.
- `pdfs/` — the RedPeg AI Onboarding reading pack:
  - `welcome-to-claude-quick-start.pdf`
  - `how-to-onboard-claude-at-redpeg.pdf`
  - `starter-skills-for-the-redpeg-team.pdf`
- `redpeg-claude-guide.html` — the standalone "Claude at RedPeg" team reference page.

## Live links it points to

- **RedPeg Curiosity Catalog** — https://red-peg-curiosity-catalog.vercel.app/ (the main companion site; the AI onboarding flow + the visual version of "the curve")
- **AI Edges YouTube videos** — five videos curated from the internal RedPeg "AI Edges" Teams channel, listed in the Resources tab.

## How to deploy

This is a static site. Push to Vercel, GitHub Pages, Netlify, or any static host.

### Vercel (recommended)
1. Connect this repo to Vercel.
2. Default settings work — no build command needed; the root is the publish directory.
3. After deploy, the primer is at the root URL; PDFs are at `/pdfs/<filename>.pdf`.

## How to update

Edit `index.html` directly. Push. Vercel redeploys automatically.

— Ryan
