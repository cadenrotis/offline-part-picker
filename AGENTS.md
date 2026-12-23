# Custom PC Part Picker

Static, local-first PC part picker. Users assemble a build from a small default
catalog, or add their own custom part when it isn't in the catalog.
No backend, no accounts, no network calls.

## Commit conventions

This repo uses [Conventional Commits](https://www.conventionalcommits.org/). The `commit` skill infers style from `git log`, so these rules override that inference: follow them even though the commits predating this file do not.

Format: `<type>: <subject>`

- **Types**: `feat`, `fix`, `docs`, `refactor`, `chore`, `test`, `revert`
- **Subject**: lowercase after the colon, imperative mood, no trailing period
- **No scopes**: this repo has no module boundaries to name
- **No breaking-change notation**: this repo has no consumers to break
- **Body**: optional; use it when the subject can't carry the why

```text
feat: add custom part entry form
fix: correct ram slot count for micro-atx boards
docs: explain compatibility rules in readme
```

The four commits predating this convention are left as-is. Don't rewrite them.

## PR conventions

PR bodies use two sections. The installed `pr` skill's default template adds a third, `## Merge Danger`; skip it — this repo has no deploy and no consumers, so a one-way/two-way door assessment is ceremony.

```markdown
## Summary

<the smallest view that makes the change clear: a tree, a diff sketch, or a short paragraph>

## Evidence

- **Before:** <screenshot, output, or failing test run>
  **After:** <screenshot, output, or passing test run>
```

Keep prose brief.

## Agent skills

### Issue tracker

Issues and specs live as GitHub issues in `cadenrotis/custom-pc-part-picker`, managed with the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five canonical triage roles, each label string equal to its role name. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
