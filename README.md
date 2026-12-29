# skills

Agent skills for Claude Code and Claude Desktop.

## Skills

| Skill | What it does | Invoke |
|---|---|---|
| [self-sufficient-build](claude/self-sufficient-build/SKILL.md) | Interviews you until a local development task is fully specified, then builds it unattended | `/self-sufficient-build <your idea>` |

## Install with npx skills

Needs [Node.js](https://nodejs.org). The [skills CLI](https://github.com/vercel-labs/skills) installs into the current project by default, or for your user with `-g`.

List the skills in this repository:

```powershell
npx skills add attilaberencsi/skills --list
```

Install one skill for Claude Code, for all your projects:

```powershell
npx skills add attilaberencsi/skills --skill self-sufficient-build -a claude-code -g
```

Install all skills into the current project only:

```powershell
npx skills add attilaberencsi/skills --skill '*' -a claude-code
```

Add `--copy` if creating symlinks fails on your machine.

## Use in Claude Code

After installing, start a new session and type `/self-sufficient-build` followed by your idea.

Without npx, copy the skill folder into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project):

```powershell
git clone https://github.com/attilaberencsi/skills.git
```

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills"; Copy-Item -Recurse .\skills\claude\self-sufficient-build "$HOME\.claude\skills\"
```

## Use in Claude Desktop

**Code tab:** it reads the same `~/.claude/skills/` folder, so the installation above is enough.

**Chat and Cowork:** upload the skill as a ZIP. From a clone of this repository:

```powershell
Compress-Archive -Path .\claude\self-sufficient-build -DestinationPath .\self-sufficient-build.zip -Force
```

Then open **Customize > Skills** (in newer versions: **Plugins > Add**), upload the ZIP and enable the skill. Menu names change between versions; see [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

A plain chat can run the interview and write the brief. The unattended build needs file and command access, so run it in Claude Code.

## Repository layout

```
claude/
  <skill-name>/
    SKILL.md
    references/     optional supporting files
```
