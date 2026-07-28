# Install

## Claude.ai

Settings → Capabilities → Skills → Upload → select `project-skill-studio.skill`.

Get that file either from the repo's release assets, or by packaging the folder yourself with skill-creator's `package_skill.py`.

## Claude Code

```bash
# available in every project
cp -r project-skill-studio ~/.claude/skills/

# or scoped to one repo
cp -r project-skill-studio /path/to/repo/.claude/skills/
```

## Also install: skill-creator

This skill uses Anthropic's **skill-creator** for authoring and packaging the skills it designs. Install it alongside. Without it you'll get skill *content* but no packaged `.skill` files.

## Format

Follows the open [Agent Skills](https://www.anthropic.com/news/skills) format, so it ports to any tool that adopts the standard.

## What Claude cannot do

**Claude cannot install a skill for you.** It can author, package and present the file — you tap Save. When a tracker row says `REINSTALL`, that means "re-present the packaged file for the owner to save", not "reinstall it yourself".

## Check it's working

Ask for a run ([[Quickstart]] step 2). A working install answers with the interview — short selection prompts about your project — rather than starting to write skills immediately.
