# skills

Personal [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview). Straight from my `.agents` directory.

## Skills

| Skill | Description |
| --- | --- |
| [`short`](skills/short/SKILL.md) | Answer with the shortest possible response — a single word or minimal phrase, no explanation. Invoke with `/short`. |

## Layout

```
.claude-plugin/marketplace.json   # Claude Code plugin marketplace manifest
skills/<skill-name>/SKILL.md      # one folder per skill (plus optional scripts/, references/, assets/)
```

Each `SKILL.md` starts with YAML frontmatter containing a `name` (matching the folder name) and a `description` saying what the skill does and when to use it.

## Install

### Claude Code (plugin marketplace)

```
/plugin marketplace add julienbreux/skills
/plugin install julienbreux-skills@julienbreux-skills
```

### Manual

Copy a skill folder into your skills directory:

```bash
cp -r skills/short ~/.claude/skills/
```

### Claude.ai

Zip a skill folder and upload it under Settings → Capabilities → Skills.

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md` with `name` and `description` frontmatter.
2. Add `./skills/<skill-name>` to the `skills` array in `.claude-plugin/marketplace.json`.
3. Add a row to the table above.

## License

[MIT](LICENSE)
