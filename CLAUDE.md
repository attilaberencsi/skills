# Repository instructions

Public collection of agent skills for AI assistants, installed with `npx skills add attilaberencsi/skills`.

## Layout

Top-level folders are skill **categories**, not platforms. Each skill lives in `<category>/<skill-name>/SKILL.md` (for example `claude/solo-build/SKILL.md`), with supporting files inside the same folder.

## README structure

In this order:

1. `## Contents`, linking to every other `##` header.
2. One `##` section per category folder, titled after the folder (`claude/` is `## Claude`). It holds only that category's skills table. Anything specific to one skill goes in its table row.
3. The generic sections: install with npx, repository layout, `Use in Claude Code`, and `Use in Claude Desktop` last.

Installation and usage instructions are written once, in the generic sections, never per category or per skill.

Whenever a command depends on the shell or operating system, give both a Windows (PowerShell) and a macOS/Linux (bash) version.

## After creating, changing, renaming or removing a skill

Update `README.md` in the same change:

- The skills table in the category's section: name, one-line description, invocation.
- The generic instructions, if the skill they use as the example changed.
- When a category folder is added, renamed or removed: its `##` section and the **Contents** list.

Then check that the CLI finds every skill:

```
npx skills add . --list
```

Skill names must be unique across categories, because `--skill` selects by name.

## Skill rules

- `name` matches the folder name (lowercase and hyphens, at most 64 characters).
- Frontmatter holds only `name` and `description`, so the same folder also uploads to Claude Desktop. `description` is at most 1024 characters.
- The repository is public: no secrets, personal data or client material.
