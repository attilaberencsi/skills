# Repository instructions

Public collection of agent skills for several AI platforms, installed with `npx skills add attilaberencsi/skills`.

## Layout

Each skill lives in `<platform>/<skill-name>/SKILL.md` (for example `claude/solo-build/SKILL.md`), with supporting files inside the same folder.

## README structure

- One `##` section per platform folder, titled after the folder (`claude/` is `## Claude`). It holds that platform's skills table, and its install and usage instructions under `###` headings.
- A `## Contents` list at the top links to every `##` header in the README.
- Instructions that apply to all platforms stay outside the platform sections.

## After creating, changing, renaming or removing a skill

Update `README.md` in the same change:

- The skills table in the platform's section: name, one-line description, invocation.
- The installation instructions, if a command, path or skill name in them changed.
- When a platform folder is added, renamed or removed: its `##` section and the **Contents** list.

Then check that the CLI finds every skill:

```
npx skills add . --list
```

Skill names must be unique across platform folders, because `--skill` selects by name.

## Skill rules

- `name` matches the folder name (lowercase and hyphens, at most 64 characters).
- Frontmatter holds only `name` and `description`, so the same folder also uploads to Claude Desktop. `description` is at most 1024 characters.
- The repository is public: no secrets, personal data or client material.
