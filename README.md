# Agent Skills Collection by Attila Berencsi

Agent skills for AI assistants, grouped into one folder per category.

## Contents

- [Claude skills](#claude-skills)
- [Install for any agent](#install-for-any-agent)
- [Install for Claude Code](#install-for-claude-code)
- [Install for Claude Desktop](#install-for-claude-desktop)
- [Manual installation](#manual-installation)
- [Repository layout](#repository-layout)

## Claude skills

| Skill | What it does | Invoke |
|---|---|---|
| [solo-build](claude/solo-build/SKILL.md) | Interviews you until a local development task is fully specified, then builds it unattended. The build needs file and command access; a plain chat can only run the interview and write the brief | `/solo-build <your idea>` |

## Install for any agent

Needs [Node.js](https://nodejs.org). The [skills CLI](https://github.com/vercel-labs/skills) asks which skills and agents to install:

```
npx skills add attilaberencsi/skills
```

It installs into the current project. Add `-g` to install for all your projects.

## Install for Claude Code

Needs [Node.js](https://nodejs.org). For all your projects:

```
npx skills add attilaberencsi/skills --skill solo-build -a claude-code -g
```

Leave out `-g` to install into the current project only.

Then start a new session and type `/solo-build` followed by your idea.

## Install for Claude Desktop

**Code tab:** follow [Install for Claude Code](#install-for-claude-code) and keep `-g`.

**Chat and Cowork:** upload the skill as a ZIP.

1. [Download this repository](https://github.com/attilaberencsi/skills/archive/refs/heads/main.zip) and extract it.
2. Compress the `claude/solo-build` folder into `solo-build.zip`. The ZIP must contain the folder itself, not only its files.
3. In Claude, open **Customize > Skills** (in newer versions: **Plugins > Add**), upload the ZIP and enable the skill. Menu names change between versions; see [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Manual installation

1. [Download this repository](https://github.com/attilaberencsi/skills/archive/refs/heads/main.zip) and extract it.
2. Pick a skill folder from the [repository layout](#repository-layout) below.
3. Copy the whole folder into your agent's skills folder. Your agent's documentation says where that is.

## Repository layout

```
claude/                          category
  solo-build/                    skill folder: copy this
    SKILL.md
    references/
      build-brief-template.md
```
