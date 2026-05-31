# Contributing — {{PROJECT_NAME}}

## Workflow

1. Pick a task from [`tasks/TODO.md`](tasks/TODO.md) and move it to `IN_PROGRESS.md`.
2. Branch: `git checkout -b <type>/<short-name>` (`feat`, `fix`, `chore`, `docs`).
3. Make small, atomic commits with clear messages.
4. Update the **changelog** (`../changelog/CHANGELOG.md`) for user-facing changes.
5. Log any **tech debt** you incur in `tech-debt/TECH_DEBT.md`.
6. Open a PR; move the task to `DONE.md` once merged.

## Commit message style

```
<type>: <summary in imperative mood>

<why this change, not just what>
```

Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `perf`.

## Definition of done

- [ ] Tests pass
- [ ] Kanban updated
- [ ] Tech debt logged (if any)
- [ ] Changelog updated (if user-facing)
