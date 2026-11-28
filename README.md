# standard-fullstack-architecture

A Claude skill that enforces a strict, modular standard on web projects with a PHP backend and a React + TypeScript frontend.

Before building anything, it asks you how you want the project designed. It then enforces one clean structure:

```
project/
├── api/   # entire backend (PHP, layered, PSR-4, JSON only)
└── src/   # entire frontend (React + TypeScript, single index.css)
```

## What it enforces

**Frontend**
- TypeScript only, strict mode, no `any`
- `src/index.css` is the only stylesheet
- Feature-based modules: `types/`, `constants/`, `services/`, `hooks/`, `components/`, `features/`, `utils/`
- One component per file, about 150 lines max
- Admin and dashboard UIs built as React routes

**Backend**
- Layers: `Core`, `Controllers`, `Services`, `Repositories`, `Middleware`
- PSR-4, PSR-12, strict types, full type hints
- No HTML/CSS/JS in PHP; uniform JSON envelope `{ ok, data, error }`
- Prepared statements, input validation, no secrets committed

**Process**
1. Ask design and requirements questions first
2. Show a file-by-file plan
3. Build backend, then frontend
4. Verify with `tsc`, build and `php -l`

## Install

### Claude Code
```bash
git clone https://github.com/Yuozarseiph/standard-fullstack-architecture.git
mkdir -p ~/.claude/skills
cp -r standard-fullstack-architecture/skills/standard-fullstack-architecture ~/.claude/skills/
```

### Claude.ai
Zip the `skills/standard-fullstack-architecture` folder and upload it under Settings > Capabilities > Skills.

## Restructure an existing project

Use [`prompts/restructure-project.md`](prompts/restructure-project.md) with any AI assistant. Attach your project zip and paste the prompt.

## Repository layout

```
.
├── README.md
├── LICENSE
├── prompts/
│   └── restructure-project.md
└── skills/
    └── standard-fullstack-architecture/
        └── SKILL.md
```

## License

MIT
