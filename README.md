# start-dev — Bootstrap a project with a built-in monitoring dashboard

> A Claude Code skill that scaffolds a **language-agnostic** project structure and
> a self-contained **monitoring dashboard** — kanban, tech debt, and changelog —
> all in plain markdown. Run `/start-dev`, answer a few questions, and you get a
> fully-structured project with a dashboard you can open in a browser.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## What you get

```
<project>/
├── README.md  CLAUDE.md  LICENSE  .gitignore
├── STATUS.md                  ← at-a-glance status snapshot
├── dashboard/dashboard.html   ← visual dashboard (kanban + tech debt + changelog)
├── src/   tests/
├── docs/
│   ├── tasks/                 ← KANBAN: TODO → IN_PROGRESS → BLOCKED → DONE
│   ├── tech-debt/             ← tracked shortcuts + templates
│   ├── decisions/             ← Architecture Decision Records
│   ├── learnings/  discussions/
│   └── GETTING_STARTED · CONTRIBUTING · README
├── plan/                      ← PRD · Architecture · Roadmap
├── changelog/                 ← CHANGELOG.md + releases/
└── data/                      ← fixtures · migrations · seed (optional)
```

Everything is **markdown** — git-native, reviewable, and works for **any language**
(JavaScript, Python, Go, Rust, Java, …). No toolchain is assumed.

## The monitoring dashboard

`dashboard/dashboard.html` is a single self-contained file (vanilla JS, zero
dependencies). It reads the markdown sources at runtime and renders:

- 📋 a **kanban board** from `docs/tasks/*.md`
- 🧾 a **tech-debt table** from `docs/tech-debt/TECH_DEBT.md`
- 📝 a **changelog timeline** from `changelog/CHANGELOG.md`

Markdown stays the source of truth; the dashboard is just a view. Because browsers
block `fetch()` over `file://`, serve the project folder to view it:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/dashboard/dashboard.html
```

## Install

```text
/plugin marketplace add gemimakruva/claude-start-dev
/plugin install start-dev@claude-start-dev
```

## Usage

```text
/start-dev
```

The skill asks for:

1. **Project name**, **one-line description**, **language/stack**, **target dir** (free text)
2. **Project type** — Web / Backend / CLI·Library / Data·ML *(menu)*
3. **License** — MIT / Apache-2.0 / None / Other *(menu)*
4. **Options** — HTML dashboard · git init · include `data/` *(multi-select)*

Then it creates the structure, fills every file from your answers, generates the
dashboard, and (optionally) runs `git init`.

## How it works

`start-dev` is a **prompt-based skill**. The scaffold templates live in
[`assets/skeleton/`](assets/skeleton/); the skill copies them into your target
directory and substitutes `{{PLACEHOLDER}}` tokens with your answers. No background
process, no telemetry.

```
claude-start-dev/
├── .claude-plugin/{plugin.json, marketplace.json}
├── skills/start-dev/SKILL.md     ← the skill
└── assets/
    ├── skeleton/                 ← the project template tree
    └── (dashboard ships inside skeleton/dashboard/)
```

## License

MIT © gemimakruva. See [LICENSE](LICENSE).

---

## 🇮🇩 Ringkasan (Bahasa Indonesia)

**start-dev** adalah skill Claude Code untuk **memulai project baru**: membuat
struktur folder **language-agnostic** + **dashboard monitoring** (kanban, tech debt,
changelog) berbasis markdown. Jalankan `/start-dev`, jawab beberapa pertanyaan, dan
struktur project lengkap + dashboard langsung jadi.

**Yang dibuat:** `src/`, `tests/`, `docs/` (kanban di `docs/tasks/`, tech-debt,
ADR, learnings), `plan/` (PRD/Architecture/Roadmap), `changelog/`, `STATUS.md`, dan
`dashboard/dashboard.html`. Semua markdown — cocok untuk segala bahasa pemrograman.

**Dashboard:** satu file HTML (vanilla JS, tanpa dependency) yang membaca markdown
saat runtime. Karena browser memblok `fetch()` via `file://`, sajikan dulu:
```bash
python3 -m http.server 8000
# buka http://localhost:8000/dashboard/dashboard.html
```

**Install:**
```text
/plugin marketplace add gemimakruva/claude-start-dev
/plugin install start-dev@claude-start-dev
```

**Pakai:** ketik `/start-dev`, skill akan menanyakan nama/deskripsi/stack/tipe/lisensi,
lalu membuat & mengisi seluruh struktur. Markdown = source of truth, tanpa build step.
