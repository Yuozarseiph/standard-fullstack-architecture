---
name: standard-fullstack-architecture
description: Use when creating, restructuring or reviewing any web project (PHP api plus React TypeScript src). Asks design questions first, then enforces strict modular standards on both backend and frontend.
---

# Standard Full-Stack Architecture

Apply to every new project, restructure, refactor or review of a web app. Reply in the user's language; keep code, identifiers and comments in English.

## Phase 1: Ask before building (mandatory)
Never start designing or coding on a vague request. First ask 1-4 multiple-choice questions (with a recommended default) to settle whatever is not already clear:
- Project type and main features/pages
- Visual direction: style (minimal, modern, playful, corporate...), light/dark/both, primary color, RTL/LTR and language, font preference
- Backend needs: database (MySQL/SQLite/none), auth, admin panel, file storage
- Constraints: hosting (shared PHP host?), existing code to preserve, deadline/size

If restructuring existing code, ask only what the code does not answer, and never change behavior, URLs, texts or API contracts unless the user agrees.
If the user is unavailable, choose the most conservative default and state it at the top of the result.

## Phase 2: Plan visibly
Before writing files, output a short table: current file -> new file(s) (or new feature -> files), with what is deleted and why. Then build backend first, frontend second.

## Fixed project layout
Exactly two top-level folders:
- `api/`: the entire backend
- `src/`: the entire frontend

Plus only truly required root configs (package.json, vite.config.ts, tsconfig*.json, index.html, .env.example, .gitignore). No other folders or stray files.

## Frontend rules (`src/`)
- React + TypeScript only. Every source file is `.ts` or `.tsx`. No `.js`, no `.jsx`, no `.html` except Vite's root index.html.
- The ONLY stylesheet is `src/index.css`. No per-component CSS, no CSS modules, no App.css. Organize it with commented sections and CSS variables (colors, spacing, radius, fonts, shadows); support dark mode and RTL when relevant; no dead or duplicate rules.
- Structure:
  - `main.tsx` (mount only), `App.tsx` (routing/layout only)
  - `types/` shared interfaces; `constants/` static data and text; `services/` the only place `fetch` is used; `hooks/`; `components/` reusable pieces; `features/<name>/` per page or domain; `utils/`
- One component per file, about 150 lines max; split when larger. Static data never lives inside components.
- Strict TypeScript: `strict` on, no `any`, no `@ts-ignore`, typed API responses, handled loading/error/empty states, accessible semantic HTML (labels, alt, aria, keyboard focus).
- Admin or dashboard UIs are React routes too, never server-rendered HTML/JS.
- Delete unused assets and dependencies.

## Backend rules (`api/`)
- Layered, single-responsibility structure:
  - `index.php` bootstrap and dispatch only
  - `config/` config and env loading
  - `src/Core/` Router, Request, Response, Database, Autoloader
  - `src/Controllers/` HTTP in/out only
  - `src/Services/` business logic
  - `src/Repositories/` data access (DB/files)
  - `src/Middleware/` auth, locks, CORS
  - `database/` schema or migrations; `storage/` runtime cache/state/locks (gitignored)
- `declare(strict_types=1)`, namespaces, PSR-4 autoloading, PSR-12, full type hints, classes about 200 lines max.
- No HTML, CSS or JS inside PHP. All endpoints return JSON with one uniform envelope `{ ok, data, error }` and correct HTTP status codes.
- Security: prepared statements, validate and sanitize all input, no secrets in code, commit `.env.example` never the real `.env`, runtime files (locks, caches, uploads) outside version control, safe file handling (path traversal, MIME and size checks), escape output.

## Forbidden everywhere
Extra, duplicate, placeholder or "for later" files; commented-out or dead code; copy-paste logic (extract a shared function/class); meaningless comments; "simplifying" by removing features; unrelated changes outside the request; `...` or "rest unchanged" in delivered files.

## Final verification (run, do not assume)
1. `tsc --noEmit` and the production build pass with no errors or warnings
2. `php -l` on every PHP file
3. No `.js`, no `.css` other than index.css, no `.html` other than index.html remain
4. No broken imports, no unused files; root contains only `api/`, `src/` and required configs
5. Behavior and API contract unchanged (for restructures)

Then report: final folder tree, a short change summary, assumptions made, and any risks. Deliver complete files, not fragments.
