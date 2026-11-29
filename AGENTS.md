# AGENTS.md

This repository is the skill collection itself. Every skill is a folder in
`.claude/skills/<name>/` holding a `SKILL.md` with `name` and `description`
frontmatter, plus optional `references/`, `reference/`, `agents/` and `scripts/`.
`.claude/skills/README.md` indexes all of them with their source and licence.

## How to use a skill

- Before working on a subject a skill covers, read its `SKILL.md`. Open a file in
  `references/` only when the `SKILL.md` names it.
- A small edit — one line, one field, a single question — needs no skill.
- A skill's `LICENSE` stays beside it; never drop it when copying the folder.

## How to add or fix a skill

- The folder name is exactly the `name` in the frontmatter; a new skill goes in
  `.claude/skills/<name>/SKILL.md`.
- Keep the source repository's wording. Where its own steps assume a terminal or a
  Mac, say so inside the skill instead of rewriting it.
- Record every addition in `.claude/skills/README.md` (group table, count, and a
  source/licence line).

## How to copy a skill into a project

```sh
cp -R .claude/skills/<name> /path/to/project/.claude/skills/
```

An agent reads skills from `.claude/skills`, `.agents/skills` or `.codex/skills`;
`.claude/skills` is the one maintained here.
