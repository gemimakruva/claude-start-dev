# Contributing to start-dev

Thanks for your interest! `start-dev` scaffolds a language-agnostic project
structure plus a self-contained markdown monitoring dashboard. Contributions
that keep the skeleton clean, portable, and dependency-free are very welcome.

## Ways to contribute

- **Improve the skeleton.** Better default docs, clearer templates (ADR, tech-debt,
  task), a more useful dashboard.
- **Keep it language-agnostic.** The scaffold must not assume a specific language or
  framework. No build step, no runtime deps in the generated project.
- **Fix bugs.** Dashboard parsing issues, leftover `{{PLACEHOLDER}}` tokens, broken
  template links.
- **Improve docs.** README clarity, examples, translations.

## Project layout

```
.claude-plugin/
├── marketplace.json     # marketplace catalog
└── plugin.json          # plugin manifest
skills/start-dev/SKILL.md # the skill itself
assets/skeleton/         # the project template that gets copied + filled
```

The skill copies `assets/skeleton/` into the new project and substitutes
`{{PLACEHOLDER}}` tokens with the user's answers. There is no build step.

## Test your change locally

```bash
# Load the plugin into a Claude Code session without installing it
claude --plugin-dir .

# Validate structure (if your Claude Code version supports it)
claude plugin validate .
```

Then run `/start-dev` in a scratch directory and confirm:

- the structure is created,
- every `{{PLACEHOLDER}}` is substituted (`grep -rn '{{' .` should find nothing), and
- `dashboard/dashboard.html` opens and renders the kanban / tech-debt / changelog.

## Pull request flow

1. Fork and create a branch (`git checkout -b improve-dashboard`).
2. Make your change. Keep `SKILL.md` frontmatter (`name`, `description`) intact.
3. Run the validation above; make sure CI passes.
4. Open a PR using the template. Explain *why* the change improves the scaffold.

## Frontmatter rules

- `name` must stay `start-dev`.
- `description` must clearly state when Claude should invoke the skill (it's how the model decides to use it).

By contributing you agree your work is licensed under the project's [MIT License](LICENSE).
