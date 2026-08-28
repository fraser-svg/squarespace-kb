# The /squarespace skill

`SKILL.md` here is the Claude Code skill that routes a Squarespace task to the right file
in this repo.

## Install

```sh
mkdir -p ~/.claude/skills/squarespace
cp SKILL.md ~/.claude/skills/squarespace/SKILL.md
```

The skill's file references assume the knowledge base is at `~/squarespace-kb/`. If you
cloned this repo elsewhere, update the paths inside `SKILL.md` to match, or clone to that
location:

```sh
git clone https://github.com/fraser-svg/squarespace-kb.git ~/squarespace-kb
```

## For other AI tools

No install needed — point the tool at this repo and have it read `AGENTS.md` first. Raw
files are fetchable directly, e.g.
`https://raw.githubusercontent.com/fraser-svg/squarespace-kb/main/02-code-injection.md`
