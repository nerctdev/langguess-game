# LangGuess Game 🌍

Challenge yourself to identify languages from around the world. A fun educational game for polyglots, travelers, and language lovers.

## Features

- **30+ languages** from every continent (Spanish, Mandarin, Arabic, Hindi, French, Russian, Japanese, German, Portuguese, Italian, Turkish, Korean, Vietnamese, Thai, Dutch, Polish, Swedish, Greek, Hebrew, Swahili, Zulu, Icelandic, Finnish, Hungarian, Czech, Romanian, Ukrainian, Malay, Tagalog, Bengali)
- **4-choice quiz** — see a text sample, pick the language
- **15-second timer** per question with countdown
- **Score & streak tracking** with progress bar
- **End screen** with final score, accuracy %, shareable result card
- **Global leaderboard** (localStorage-based high scores)
- **Sound effects** via Web Audio API (correct/wrong/timer)
- **RTL support** — `dir="auto"` and CSS logical properties
- **i18n-ready** — English UI with structured translation object
- **Keyboard navigation** — 1–4 keys for answers
- **Confetti** on correct answer
- **Mobile-first responsive** — works from 320px up
- **Zero dependencies** — single HTML file deploy

## Tech

Built with Vite + vanilla JavaScript. Single-file deploy (`index.html` with embedded CSS + JS).

## Setup

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

Output goes to `dist/` — a single `index.html` ready to deploy anywhere.

## Deploy

The `dist/index.html` is fully self-contained. Drop it on any static host (Netlify, Vercel, Cloudflare Pages, GitHub Pages, S3, etc.).

---

Made by [nerct.dev](https://nerct.dev)

---

Built by [nerct.dev](https://nerct.dev) — collection of useful tools.
