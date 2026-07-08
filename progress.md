# Project: laravel-react-learn

**Purpose:** Learning project. Goal is to learn React + Tailwind (frontend) and Laravel + SQLite (backend) — the frameworks themselves, not surrounding libraries. User builds a real backend they DON'T fully memorize, then practices connecting a frontend to it purely via its API, like a real job would require.

> **If you're an LLM picking this up in a new chat:** read this whole file before doing anything. It is the source of truth for decisions made, current state, and what to do next. Do not re-litigate decisions in "Rules & Policy" unless the user explicitly asks to change them.

---

## Rules & Policy (decided 2026-07-07, do not violate without user asking to change)

1. **Frameworks over libraries.** Prefer built-in framework tooling before reaching for 3rd party packages. The point is to learn Laravel and React deeply, not to learn a library ecosystem on top of them.
2. **Exceptions = things expected as baseline industry knowledge.** Decided case by case. So far:
   - **React Router** — allowed from the start (industry standard, not part of React core, but expected knowledge for any React role).
   - **axios — NOT allowed.** Use native `fetch` only. Forces understanding of what axios abstracts.
   - **Laravel Sanctum — allowed.** It's an official first-party Laravel package (SPA token auth), counts as "framework tool."
3. **User writes/runs all code and commands themselves.** Claude's job is to instruct step-by-step, explain, answer questions, and keep this file updated — not to scaffold or write the app code directly, unless the user explicitly asks Claude to do a step.
4. **Everything committed to GitHub.** One repo, two top-level folders: `backend/` (Laravel) and `frontend/` (React + Tailwind + Vite). Single `progress.md` at repo root (this file).
5. Local path: `~/Programming/laravel-react-learn`. Repo name: `laravel-react-learn` (not yet created on GitHub).

## Stack

- **Backend:** Laravel (latest), SQLite (`database/database.sqlite`), API-only (`routes/api.php`, no Blade views), Sanctum for auth (added later once basic CRUD works).
- **Frontend:** React via Vite, Tailwind CSS, React Router, native `fetch` for HTTP, built-in hooks (`useState`/`useContext`) for state — no Redux/Zustand/etc.

## Environment (verified 2026-07-07)

- PHP 8.5.4, Composer 2.9.5, Node v22.22.1, npm 9.2.0, git 2.53.0, gh 2.96.0 — all installed, no setup needed.

---

## Roadmap / Milestones

- [ ] 0. Repo scaffolding: git init, backend Laravel install, frontend Vite+React+Tailwind install, initial commit, push to GitHub
- [ ] 1. Backend: one real resource (e.g. `tasks` or `notes`) — migration, model, controller, `api.php` routes, tinker/test via curl or Postman-less (curl) — full CRUD, no auth yet
- [ ] 2. Frontend: list + display data from that endpoint using `fetch`, Tailwind styling, no router yet needed for a single list view
- [ ] 3. Frontend: create/edit/delete forms wired to the API (full CRUD from UI)
- [ ] 4. Add React Router: multiple views/pages (e.g. list page, detail page, create page) with real URLs
- [ ] 5. Backend: add Sanctum auth (register/login/logout), protect routes
- [ ] 6. Frontend: login/register forms, store auth state, protected views
- [ ] 7. (stretch, TBD) second resource with a relationship (e.g. tasks belong to a project) to practice foreign keys / nested API design

## Current Status

**Milestone 0 — in progress.**

- `git init` done at repo root.
- Backend: `composer create-project laravel/laravel backend` done. SQLite already default in `.env` (`DB_CONNECTION=sqlite`), `database/database.sqlite` auto-created by installer. Default migrations (`users`, `cache`, `jobs`) already applied automatically during install — confirmed via `php artisan migrate` (reported "Nothing to migrate").
- Frontend: `npm create vite@latest frontend -- --template react` done, `npm install` done.
- Tailwind v4 installed (`npm install tailwindcss @tailwindcss/vite`) and wired: `@tailwindcss/vite` plugin added to `vite.config.js`, `src/index.css` reduced to just `@import "tailwindcss";` (user deleted the Vite starter template's custom CSS entirely rather than layering it — template's default landing-page styling is gone, `App.jsx` still references the old markup/classes but they no longer do anything special).
- Verified working: added `className="text-red-500 underline"` to the `<h1>` in `App.jsx` as a smoke test — rendered correctly.
- Learned along the way: Tailwind v4 wraps utilities in CSS `@layer`, and unlayered CSS rules always beat layered ones regardless of specificity — this is why the original template's plain `h1 { color }` rule was silently overriding a Tailwind color utility. Not an issue anymore since the template CSS was deleted, but worth remembering if custom global CSS gets reintroduced later (wrap it in `@layer base { }` so Tailwind utilities can still override it).
- **Not yet done:** first commit, GitHub repo creation/push.
- Aside: user hit an unrelated Neovim/VSCode syntax-highlighting glitch (HTML rendering white in editor) while doing this. Explicitly deferred to a separate chat — not a project blocker, ignore unless user brings it back up.

## Next Step

1. `App.jsx` still has leftover Vite starter template markup/imports (logos, counter button, docs/social links) — decide whether to strip it down to a blank slate before first commit, or commit as-is and clean up when building the real UI in milestone 2.
2. First commit (backend + frontend), create GitHub repo via `gh repo create`, push.
3. Then start Milestone 1: first real backend resource (migration/model/controller/routes).

## Decision Log

- 2026-07-07: Stack + policy decided (see Rules & Policy above). Project directory created at `~/Programming/laravel-react-learn`. progress.md created.
- 2026-07-08: Backend (Laravel+SQLite) and frontend (Vite+React+Tailwind v4) both scaffolded and Tailwind verified working. Not yet committed/pushed to GitHub.
