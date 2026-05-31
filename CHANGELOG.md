# Changelog

All notable changes to this project are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/);
this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] — 2026-06-01

### Fixed
- **Dashboard miscounted tech debt.** The parser read `### DEBT-…` example lines
  inside fenced code blocks (e.g. a "How to Log Debt" guide) as real entries.
  `stripComments()` now also strips ``` fenced blocks, and `parseDebt()` resets
  the active priority section on any non-`Priority` `##` heading and requires a
  digit after `DEBT-`. *(Caught while retrofitting the data-intel project.)*

## [1.0.0] — 2026-06-01

### Added
- Initial public release of the **start-dev** Claude Code skill.
- Language-agnostic project skeleton: `src/`, `tests/`, `docs/` (kanban, tech-debt,
  ADRs, learnings, discussions), `plan/` (PRD/Architecture/Roadmap), `changelog/`,
  `data/`, `STATUS.md`.
- Self-contained `dashboard/dashboard.html` (vanilla JS) that renders kanban,
  tech debt, and changelog from the markdown sources at runtime.
- Context-driven scaffolding: the skill asks name/description/stack/type/license,
  then fills every file via `{{PLACEHOLDER}}` substitution.
- Packaged as a Claude Code plugin (`plugin.json` + `marketplace.json`).
- Bilingual README (English + Bahasa Indonesia).
