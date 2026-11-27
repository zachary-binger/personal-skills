# Skill authoring

- Maintain one portable Agent Skills package per skill under `.agents/skills/<name>/`. Codex and OpenCode discover this directory. Add a relative directory symlink under `.claude/skills/` for Claude Code.
- Use standard `SKILL.md` frontmatter with a concise `name` and `description`. Write shared instructions in client-neutral terms and resolve supporting files relative to the skill directory.
- Use progressive disclosure. Keep the discovery description short, put the common workflow in `SKILL.md`, and link to supporting files at the steps where their details are needed.
