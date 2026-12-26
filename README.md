# The Guild Hall — My 2027 Quest Board

An interactive, mobile-friendly vision board by Phyllis Mielke, created with ChatGPT for the Handshake × OpenAI 2027 Vision Board Challenge, December 2026.

[Open the live project](https://guild-hall-2027-quest-board.lunascanopy.chatgpt.site/)

## Purpose
As a psychology student interested in human factors, cognition, and human–AI interaction, I wanted to turn a traditional vision board into an engaging tool that helps people translate goals into manageable actions.

## Features
- Eight illustrated fantasy quests with customizable names, visions, icons, and up to five milestones per quest.
- Candle-based progress visualization driven by completed milestones rather than elapsed time.
- Local progress saving and reduced-motion settings.
- Optional ChatGPT-assisted milestone planning, with explicit human review and editing. No embedded API or model is required.

## Run locally
Plain HTML, CSS and JavaScript; no build dependencies or API key required. From the repository root, run:

```sh
python -m http.server 8000 --directory dist
```

Open http://localhost:8000 in your browser.

## Source layout
- `dist/index.html` — page structure
- `dist/style.css` — responsive visual design and animations
- `dist/app.js` — interactions, milestone logic and local storage
- `dist/assets/` — original AI-assisted illustrations

## Limitations and privacy
Progress is stored locally in the browser, not synced between devices. Clearing browser data can remove it. The ChatGPT handoff is optional and sends nothing automatically. Avoid entering sensitive personal information.

## Development record
This repository preserves the application files from the competition publication (Site version 5, December 26, 2026). Hosting-specific metadata is omitted and this documentation is added for the portfolio.

A standalone prototype for the wider Black Bull Guild Hall project. See also [Resume Card — AI-Powered Interruption Recovery](https://github.com/mybeautifulmesslife/resume-card-mvp).

**I'm Not Done.** — Phyllis Mielke
