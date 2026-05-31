# CLAUDE.md — AI Assistant Instructions for {{PROJECT_NAME}}

Instructions for any AI coding assistant (Claude Code, etc.) working in this repo.

## Project context

- **What:** {{PROJECT_DESCRIPTION}}
- **Stack:** {{STACK}}
- **Type:** {{PROJECT_TYPE}}

## Working agreements

1. **Update the board.** When you start a task, move it to `docs/tasks/IN_PROGRESS.md`; when done, to `docs/tasks/DONE.md`. Keep the kanban honest.
2. **Log tech debt.** If you take a shortcut, record it in `docs/tech-debt/TECH_DEBT.md` using `_DEBT_TEMPLATE.md`.
3. **Record decisions.** Architectural choices go in `docs/decisions/` as an ADR (`_ADR_TEMPLATE.md`).
4. **Keep the changelog.** User-facing changes go in `changelog/CHANGELOG.md` (Keep a Changelog format).
5. **Refresh the dashboard.** After updating the markdown sources, the dashboard at `dashboard/dashboard.html` reflects them automatically (it reads the markdown at runtime).

## Conventions

- Source code lives under `src/`; tests under `tests/`.
- Planning docs (PRD, Architecture, Roadmap) live under `plan/`.
- Prefer small, atomic commits with clear messages.

## Definition of done

- [ ] Code works and is tested
- [ ] Kanban updated
- [ ] Tech debt logged (if any)
- [ ] Changelog updated (if user-facing)
