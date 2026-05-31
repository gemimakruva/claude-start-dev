# Task Template

Copy a line into the appropriate board file. Keep IDs unique and sequential.

```
- [ ] **T-###** <Title> — <one-line description> `priority:critical|high|medium|low` `tag:<area>`
```

**Conventions**
- `T-###` — unique task id (T-001, T-002, …).
- `priority:` — drives ordering on the dashboard.
- `tag:` — optional area label (e.g. `backend`, `ui`, `infra`).
- Mark `[x]` only when moving to `DONE.md`.

**Lifecycle:** `TODO.md` → `IN_PROGRESS.md` → (`BLOCKED.md`) → `DONE.md`
