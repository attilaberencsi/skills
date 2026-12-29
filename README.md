# skills

Agent skills for AI assistants, grouped into one folder per category.

## Contents

- [Claude](#claude)
- [Install with npx skills](#install-with-npx-skills)
- [Repository layout](#repository-layout)
- [Use in Claude Code](#use-in-claude-code)
- [Use in Claude Desktop](#use-in-claude-desktop)

## Claude

Skills in [`claude/`](claude/).

| Skill | What it does | Invoke |
|---|---|---|
| [solo-build](claude/solo-build/SKILL.md) | Interviews you until a local development task is fully specified, then builds it unattended. The build needs file and command access, so run it in Claude Code; a plain chat can only run the interview and write the brief | `/solo-build <your idea>` |

## Install with npx skills

Needs [Node.js](https://nodejs.org). The [skills CLI](https://github.com/vercel-labs/skills) installs into the current project by default, or for your user with `-g`. The examples use `solo-build`; replace it with the skill you want.

List the skills in this repository:

```
npx skills add attilaberencsi/skills --list
```

Install a skill for Claude Code, for all your projects:

```
npx skills add attilaberencsi/skills --skill solo-build -a claude-code -g
```

Install a skill into the current project only:

```
npx skills add attilaberencsi/skills --skill solo-build -a claude-code
```

Add `--copy` if creating symlinks fails on your machine.

## Repository layout

```
<category>/          for example claude/
  <skill-name>/
    SKILL.md
    references/      optional supporting files
```

## Use in Claude Code

After installing, start a new session and type `/` followed by the skill name, for example `/solo-build`.

Without npx, copy the skill folder into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project). Clone the repository first:

```
git clone https://github.com/attilaberencsi/skills.git
```

Then copy, on Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills"; Copy-Item -Recurse .\skills\claude\solo-build "$HOME\.claude\skills\"
```

On macOS or Linux:

```bash
mkdir -p ~/.claude/skills && cp -r skills/claude/solo-build ~/.claude/skills/
```

## Use in Claude Desktop

**Code tab:** it reads the same `~/.claude/skills/` folder as Claude Code, so an installation for all your projects is enough.

**Chat and Cowork:** upload the skill as a ZIP. Create it from the root of a clone of this repository.

On Windows (PowerShell):

```powershell
Compress-Archive -Path .\claude\solo-build -DestinationPath .\solo-build.zip -Force
```

On macOS or Linux:

```bash
(cd claude && zip -r ../solo-build.zip solo-build)
```

Then open **Customize > Skills** (in newer versions: **Plugins > Add**), upload the ZIP and enable the skill. Menu names change between versions; see [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
