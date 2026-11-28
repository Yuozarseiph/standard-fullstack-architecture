# Restructure Prompt

Paste this together with your project zip into any AI assistant.

---

You are a senior full-stack architect. The attached project is disorganized. Your job is a **complete restructure**, not a rewrite and not a behavior change. Everything that works today must keep working exactly the same.

## Final structure (non-negotiable)
Only two top-level folders:
- `api/`: the entire backend (PHP)
- `src/`: the entire frontend (React + TypeScript)

Root configs only when truly required. No extra files.

## Frontend (`src/`)
1. The only CSS file is `src/index.css`. Merge and delete every other stylesheet. Use CSS variables and commented sections; no dead or duplicate rules.
2. TypeScript only (`.ts`/`.tsx`). No `.js`, no `.html` except Vite's `index.html`.
3. Convert any server-rendered admin UI (HTML/JS/CSS) into React + TypeScript components inside the SPA. The backend returns JSON only.
4. Feature-based modular structure: `types/`, `constants/`, `services/` (the only place with `fetch`), `hooks/`, `components/`, `features/`, `utils/`.
5. One component per file, about 150 lines max. Split large components and move static data to `constants/`.
6. Strict TS: no `any`, no `@ts-ignore`, typed API responses, loading/error/empty states handled.
7. Remove unused assets and dependencies.

## Backend (`api/`)
1. Layered architecture: `Core/`, `Controllers/`, `Services/`, `Repositories/`, `Middleware/`, `config/`, `database/`, `storage/`.
2. Split large classes by responsibility (about 200 lines max each).
3. Namespaces, PSR-4, PSR-12, `declare(strict_types=1)`, full type hints.
4. No HTML/CSS/JS in PHP. Uniform JSON envelope `{ ok, data, error }` with correct HTTP status codes.
5. Security: prepared statements, input validation, no secrets in code, commit `.env.example` only, runtime files (locks, caches) in a gitignored `storage/`.
6. Preserve all existing behavior exactly: routes, secret admin path logic, locking, hash verification.

## Forbidden
Extra or placeholder files, dead or commented-out code, copy-paste duplication, meaningless comments, removing features, changing URLs/texts/API contracts, changes outside this restructure.

## Process
1. Read the whole zip. Output a table: current file -> new file(s), plus what is deleted and why.
2. List all current endpoints and response formats and preserve them.
3. Restructure the backend first, then the frontend.
4. Verify: `tsc --noEmit`, production build, `php -l` on all PHP, no leftover `.js`/extra `.css`/extra `.html`, no broken imports or unused files, root contains only `api/` and `src/` plus required configs.
5. Deliver the final folder tree, a short change summary, assumptions/risks, then every file in full (no "..." placeholders).

If something is ambiguous, choose the safest option that does not break current behavior and note it in the report.
