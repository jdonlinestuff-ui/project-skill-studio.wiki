# Install

Two minutes. And one thing Claude genuinely cannot do for you.

## Claude.ai

Settings → Capabilities → Skills → Upload → pick `project-skill-studio.skill`.

Get that file from the repo's release assets, or package the folder yourself with skill-creator's `package_skill.py`.

## Claude Code

```bash
# available in every project
cp -r project-skill-studio ~/.claude/skills/

# or scoped to one repo
cp -r project-skill-studio /path/to/repo/.claude/skills/
```

## Install skill-creator too

This skill uses Anthropic's **skill-creator** to author and package what it designs. Skip it and you get skill *content* with no packaged `.skill` files at the end — which is most of the value gone.

## The thing Claude can't do

**Claude cannot install a skill into your account.** It writes them, packages them, and hands you the files. You tap Save.

So when a tracker row says `REINSTALL`, that means "present the packaged file again so the owner can save it". It is not a state Claude can clear on its own, and it will never mark something installed on your behalf.

## Check it took

Ask for a run ([[Quickstart]] step 2). A working install answers with the **interview** — short questions about your project. If it starts writing skills immediately, something didn't load.

## Format

Built on the open [Agent Skills](https://www.anthropic.com/news/skills) format, so it ports to anything that adopts the standard.
