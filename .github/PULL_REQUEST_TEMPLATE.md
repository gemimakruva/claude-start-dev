## What this changes

A short summary of the change.

## Why it improves the scaffold

Explain the user benefit.

## Type

- [ ] Skeleton / template improvement
- [ ] Dashboard improvement
- [ ] Bug fix (placeholder leak, broken link, parsing issue)
- [ ] Docs
- [ ] Other

## Checklist

- [ ] `SKILL.md` frontmatter still has `name: start-dev` and a clear `description`
- [ ] Scaffold stays language-agnostic and dependency-free
- [ ] `grep -rn '{{' .` finds no leftover placeholders in a generated project
- [ ] Validated locally (`claude --plugin-dir .` and/or `claude plugin validate .`)
- [ ] CI passes
- [ ] No secrets or personal data committed
