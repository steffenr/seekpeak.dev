# AGENTS.md

Guidance for AI coding agents (and humans) working on Seek Peak. This file is the entry point: it holds the workflow and the checks and links the topic pages under [docs/knowledge/](docs/knowledge/), so a task only loads what it needs.

## Project

**Seek Peak** is a zero-dependency static page that tells a visitor whether the DeepSeek API is currently billed at peak (2×) or off-peak rates, in their own timezone. The verdict is computed on UTC and is identical for every visitor; the timezone only changes which clocks are displayed. `api/` is a separate read-only Symfony JSON API.

- [README.md](README.md) — user-facing overview, configuration and project layout.
- [DESIGN.md](DESIGN.md) — domain model, architecture, build pipeline, verification strategy and theme system.
- Committed decisions under [docs/](docs/): [ADR-001](docs/ADR-001-verdict-model.md), [ADR-002](docs/ADR-002-boundaries-and-config.md), [ADR-003](docs/ADR-003-deliverable.md), [ADR-004](docs/ADR-004-weekend-off-peak.md), [ADR-005](docs/ADR-005-chinese-public-holidays.md) and [GLOSSARY.md](docs/GLOSSARY.md).

## Workflow

1. Inspect the affected code, callers and tests. Start with the matching knowledge page below.
2. Follow cross-links when a change spans domains. Reuse existing patterns and keep the change focused.
3. Add a regression test for every bug fix. Run the checks and report any gaps.

## Knowledge

- [Verification](docs/knowledge/verification.md) — the build → verify gate, `verify.cjs` conventions, what the suite covers.
- [Frontend](docs/knowledge/frontend.md) — `src/` conventions, pure logic vs. renderers, Tailwind, themes.
- [Status API](docs/knowledge/status-api.md) — the `api/` Symfony app, shared verdict fixtures and deployment prerequisites.
- [Provider audit](docs/knowledge/provider-audit.md) — `credits.json`, `scripts/audit-credits.mjs` modes and guardrails.

## Checks

The standard gate is `npm run build && node scripts/verify.cjs` (or `yarn validate`) and must be green before finishing a task. CI runs it through [.github/workflows/validate.yml](.github/workflows/validate.yml).

- `api/` has its own lifecycle: `cd api && composer install && vendor/bin/phpunit` (CI job `validate-api`).
- The provider audit is read-only: `npm run audit:credits` validates `credits.json` offline.

## Git / workflow

- The repo is git on branch **`develop`**. **User preference: the working tree is intentionally left uncommitted** — do not run `git commit` unless explicitly asked.
- Feature work follows the superpowers flow: brainstorm → spec in `docs/superpowers/specs/` → plan in `docs/superpowers/plans/` → execute → verify. Design/architecture decisions go to `docs/ADR-*.md` + `docs/GLOSSARY.md`.
- The shell is restrictive: `node -e`/`-p` and `nohup`/`pgrep`/`lsof` are blocked — put one-off node eval in a script file under `scripts/`. On macOS, `grep` needs `--` before patterns starting with `-`.
- Visual/browser smoke tests need a human or Browser MCP (not connected by default) — open `dist/index.html`.
