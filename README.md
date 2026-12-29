# skills

Agent skills for AI assistants, grouped into one folder per platform.

## Contents

- [Install with npx skills](#install-with-npx-skills)
- [Claude](#claude)
- [Repository layout](#repository-layout)

## Install with npx skills

Needs [Node.js](https://nodejs.org). The [skills CLI](https://github.com/vercel-labs/skills) installs into the current project by default, or for your user with `-g`.

List the skills in this repository:

```powershell
npx skills add attilaberencsi/skills --list
```

Each platform section below has its own install commands. Add `--copy` if creating symlinks fails on your machine.

## Claude

Skills for Claude Code and Claude Desktop, in [`claude/`](claude/).

| Skill | What it does | Invoke |
|---|---|---|
| [solo-build](claude/solo-build/SKILL.md) | Interviews you until a local development task is fully specified, then builds it unattended | `/solo-build <your idea>` |

### Install

Install one skill for Claude Code, for all your projects:

```powershell
npx skills add attilaberencsi/skills --skill solo-build -a claude-code -g
```

Install a skill into the current project only:

```powershell
npx skills add attilaberencsi/skills --skill solo-build -a claude-code
```

### Use in Claude Code

After installing, start a new session and type `/solo-build` followed by your idea.

Without npx, copy the skill folder into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project):

```powershell
git clone https://github.com/attilaberencsi/skills.git
```

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills"; Copy-Item -Recurse .\skills\claude\solo-build "$HOME\.claude\skills\"
```

### Use in Claude Desktop

**Code tab:** it reads the same `~/.claude/skills/` folder, so the installation above is enough.

**Chat and Cowork:** upload the skill as a ZIP. From a clone of this repository:

```powershell
Compress-Archive -Path .\claude\solo-build -DestinationPath .\solo-build.zip -Force
```

Then open **Customize > Skills** (in newer versions: **Plugins > Add**), upload the ZIP and enable the skill. Menu names change between versions; see [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

A plain chat can run the interview and write the brief. The unattended build needs file and command access, so run it in Claude Code.

## Repository layout

```
<platform>/          for example claude/
  <skill-name>/
    SKILL.md
    references/      optional supporting files
```
