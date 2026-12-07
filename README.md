# ReviewForge (`code-review-app`)

An AI-powered code review web application built with React, Vite, Cloudflare Workers, and Cloudflare D1. Paste or upload a source snippet to get a structured code review—including an overall quality score, bug & security findings, performance & optimization suggestions, complexity analysis, and refactored code—persisted in a database with review history and metrics.

## Features

- **AI Code Review (`/review`)**: Paste code, paste from clipboard, or upload a file; choose a language (`Python`, `Java`, `C`, `C++`, `JavaScript`, `TypeScript`); and inspect tabbed feedback across **Overview**, **Bugs**, **Security**, **Performance**, **Optimisation**, and **Refactored Code**.
- **Review History (`/history`)**: Browse saved reviews, filter by language, code, or summary, re-run any snippet in the editor, or delete entries.
- **Metrics Dashboard (`/metrics`)**: Track total reviews, average quality score, most reviewed language, most common issue category, score trends over time, and issue counts by category.
- **Languages Directory (`/languages`)**: Pick a supported language card to jump straight into `/review` with that language pre-selected.

## Tech Stack

- **Frontend:** React 19, Vite 8, React Router 7, Oxlint (`client/`)
- **Backend / Edge Runtime:** Cloudflare Workers (`worker/index.js`) with `@cloudflare/vite-plugin` and Workers Static Assets (SPA fallback)
- **Database:** Cloudflare D1 (`migrations/0001_init.sql`)
- **AI Provider:** OpenRouter Chat Completions API (`openrouter/free` model)
- **Legacy / Standalone Local Server (optional):** Node.js, Express 5, `better-sqlite3` (`server/`)

## Project Structure

```text
code-review-app/
├── client/                  # React + Vite frontend & wrangler.jsonc
│   ├── src/
│   │   ├── pages/           # Home, CodeReview, History, Metrics, Languages, About
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── vite.config.js
│   └── wrangler.jsonc       # Cloudflare Workers & D1 configuration
├── worker/
│   └── index.js             # Cloudflare Worker API routes & asset serving
├── migrations/
│   └── 0001_init.sql        # D1 schema for the `reviews` table
├── server/                  # Optional local Express + SQLite backend
│   ├── db.js
│   └── index.js
└── package.json             # Root scripts (dev, build, lint, deploy)
```

## Getting Started

### Prerequisites

- Node.js & npm
- A [Cloudflare](https://dash.cloudflare.com/) account (for Workers & D1 deployment)
- An [OpenRouter](https://openrouter.ai/) API key (`OPENROUTER_API_KEY`)

### 1. Install dependencies

```bash
npm --prefix client install
```

*(Optional, only if running the standalone Express backend in `server/`)*:

```bash
npm --prefix server install
```

### 2. Configure database & secrets

Apply the D1 migration for local development (or `--remote` for production):

```bash
npx --prefix client wrangler d1 migrations apply code-review-db --local
```

Set `OPENROUTER_API_KEY` for local Worker development (for example in `client/.dev.vars`) and as a Worker secret for production:

```bash
npx --prefix client wrangler secret put OPENROUTER_API_KEY
```

### 3. Run locally

From the repository root:

```bash
npm run dev
```

### 4. Lint, build, and deploy

```bash
npm run lint
npm run build
npm run deploy
```

`npm run deploy` builds the Vite client and runs `wrangler deploy` using `client/wrangler.jsonc`.

## API Endpoints

Implemented in `worker/index.js` (and mirrored in `server/index.js`):

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/health` | Health check (`{ "ok": true }`) |
| `POST` | `/api/review` | Accepts `{ code, language }`, generates a review via OpenRouter, saves it, and returns `{ review }` |
| `GET` | `/api/reviews` | Returns all saved reviews ordered newest first |
| `DELETE` | `/api/reviews/:id` | Deletes a saved review by numeric ID (`204 No Content`) |
