# Repository instructions

Public collection of agent skills, installed with `npx skills add attilaberencsi/skills`.

## Layout

Each Claude skill lives in `claude/<skill-name>/SKILL.md`, with supporting files inside the same folder.

## After creating, changing, renaming or removing a skill

Update `README.md` in the same change:

- The **Skills** table: name, one-line description, invocation.
- The installation instructions, if a command, path or skill name in them changed.

Then check that the CLI finds every skill:

```
npx skills add . --list
```

## Skill rules

- `name` matches the folder name (lowercase and hyphens, at most 64 characters).
- Frontmatter holds only `name` and `description`, so the same folder also uploads to Claude Desktop. `description` is at most 1024 characters.
- The repository is public: no secrets, personal data or client material.
