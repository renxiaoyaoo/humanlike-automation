# Humanlike Automation

A skill that makes an agent operate a browser or an app the way a person would: uneven rhythm, curved pointer movement, character-by-character typing, scroll in bursts, and a session shape that branches instead of going straight to the target.

English is the canonical version. A Chinese version is included.

## Files

- `SKILL.md` — the skill, in English (canonical)
- `SKILL.zh-CN.md` — the skill, in Chinese
- `SKILL.bilingual.md` — English/Chinese comparison, for human reading
- `references/interaction.md` — interaction details, wait budgets, quantitative ranges, platform notes, checklists
- `references/sources.md` — sources, rule basis, scope and limits

## Use

Copy this folder into your agent's skills directory, or point your agent at `SKILL.md`. The skill applies when an agent acts in a browser or an app for the user, especially on a signed-in social network, marketplace, chat app or other account-sensitive platform.

- Claude Code: copy to `~/.claude/skills/humanlike-automation/`
- Other agents: copy to the agent's skills directory; `SKILL.md` carries its own frontmatter (`name`, `description`, `license`), so no agent-specific metadata file is required. `skill.yaml` is included only as a Muse adapter.

Rules are graded `MUST` / `SHOULD` / `MAY`. `MUST` is a hard rule. `SHOULD` is the default. `MAY` is adjustable. Humanlike operation is the default; the behavioral parameters in `references/interaction.md` are reference ranges, not a verified safety standard.

## Limits

This skill has not been tested for compatibility on live platforms. Its rules are design judgments, not measured platform results.

## License

MIT. See `LICENSE`.
