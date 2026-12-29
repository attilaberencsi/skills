# Repository instructions

Public collection of agent skills for AI assistants, installed with `npx skills add attilaberencsi/skills`.

## Layout

Top-level folders are skill **categories**, not platforms. Each skill lives in `<category>/<skill-name>/SKILL.md` (for example `claude/solo-build/SKILL.md`), with supporting files inside the same folder.

## README structure

In this order:

1. `## Contents`, linking to every other `##` header.
2. One `##` section per category folder, titled `<Folder> skills` (`claude/` is `## Claude skills`). It holds only that category's skills table. Anything specific to one skill goes in its table row.
3. Four separate installation guides, never mixed with each other: `Install for any agent`, `Install for Claude Code`, `Install for Claude Desktop` and `Manual installation`.
4. `Repository layout` last. It lists the actual skill folders and files, because `Manual installation` points to it.

`Manual installation` needs no shell commands: download, then copy the skill folder into the agent's skills folder.

Whenever a command depends on the shell or operating system, give both a Windows (PowerShell) and a macOS/Linux (bash) version.

### npx install commands

**No `-a` / `--agent` option**, except in `Install for Claude Code`, which uses `-a claude-code`. The skills CLI asks the user for the target agent itself (it skips the question with `-y` or when an agent runs the command).

## CLAUDE.md and skills

> **IMPORTANT: `CLAUDE.md` and skills can conflict.** Claude Code does not rank one above the other and does not fall back from one to the other. `CLAUDE.md` loads at the start of every session; a skill's description is listed at the start and its body loads when the skill is used. If their instructions contradict each other, **Claude may follow either one**.

- A skill must not rely on overriding a project's `CLAUDE.md`, or contradict this file. When writing or changing a skill, check for both.
- Claude Code finds skills in `.claude/skills/` (project) and `~/.claude/skills/` (user) whether or not a `CLAUDE.md` exists. It does not read `.agents/skills/`.
- The "only if there is no `CLAUDE.md`" fallback applies to **`AGENTS.md`**, not to skills: by default Claude Code reads `AGENTS.md` only when no `CLAUDE.md` or `CLAUDE.local.md` is in the working directory or above it.

Sources: [memory](https://code.claude.com/docs/en/memory), [skills](https://code.claude.com/docs/en/skills), [features overview](https://code.claude.com/docs/en/features-overview).

## After creating, changing, renaming or removing a skill

Update `README.md` in the same change:

- The skills table in the category's section: name, one-line description, invocation.
- The **Repository layout** tree.
- The installation guides, if the skill they use as the example changed.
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
