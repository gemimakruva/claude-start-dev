# {{PROJECT_NAME}}

{{PROJECT_DESCRIPTION}}

- **Stack:** {{STACK}}
- **Type:** {{PROJECT_TYPE}}
- **License:** {{LICENSE}}
- **Created:** {{DATE}}

## Getting started

See [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md).

```bash
# install dependencies (adjust for your stack)
# run the app
# run tests
```

## Project layout

| Path | Purpose |
|------|---------|
| `src/` | Application / library source code |
| `tests/` | Automated tests |
| `docs/` | Documentation + project monitoring (kanban, tech debt, ADRs) |
| `plan/` | Product & architecture planning (PRD, Architecture, Roadmap) |
| `changelog/` | Release notes (`CHANGELOG.md` + `releases/`) |
| `data/` | Fixtures, migrations, seed data *(optional)* |
| `dashboard/` | Self-contained HTML project dashboard |
| `STATUS.md` | At-a-glance project status (kanban + debt + changelog summary) |

## Project monitoring

This project tracks its own health in plain markdown (git-native, no tooling required):

- 📋 **Kanban** — [`docs/tasks/`](docs/tasks/) (`TODO` → `IN_PROGRESS` → `BLOCKED` → `DONE`)
- 🧾 **Tech debt** — [`docs/tech-debt/TECH_DEBT.md`](docs/tech-debt/TECH_DEBT.md)
- 📝 **Changelog** — [`changelog/CHANGELOG.md`](changelog/CHANGELOG.md)
- 📊 **Dashboard** — open [`dashboard/dashboard.html`](dashboard/dashboard.html) in a browser for a visual view
- 📍 **Status snapshot** — [`STATUS.md`](STATUS.md)

## License

{{LICENSE}} © {{YEAR}} {{AUTHOR}}
