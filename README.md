# Humanlike Automation

中文版：[README.zh-CN.md](README.zh-CN.md)

A skill that makes an agent operate a browser or an app the way a person would: uneven rhythm, curved pointer movement, character-by-character typing, scroll in bursts, and a session shape that branches instead of going straight to the target.

English is the canonical version. A Chinese version is included.

## Files

- `SKILL.md` — the skill, in English (canonical)
- `SKILL.zh-CN.md` — the skill, in Chinese
- `SKILL.bilingual.md` — English/Chinese comparison, for human reading
- `references/interaction.md` — interaction details, wait budgets, quantitative ranges, platform notes, checklists
- `references/sources.md` — sources, rule basis, scope and limits

## Install

No command needed. Tell your agent, in plain language:

```
Install humanlike-automation-skill from renxiaoyaoo/humanlike-automation-skill.
```

Or in Chinese:

```
安装 renxiaoyaoo/humanlike-automation-skill 这个 skill。
```

The agent runs the install for you. The command behind it is one line:

```sh
npx skills add renxiaoyaoo/humanlike-automation-skill
```

Manual install also works:

```sh
git clone https://github.com/renxiaoyaoo/humanlike-automation-skill.git ~/.claude/skills/humanlike-automation-skill
```

## Use

The skill applies when an agent acts in a browser or an app for the user, especially on a signed-in social network, marketplace, chat app or other account-sensitive platform.

`SKILL.md` carries its own frontmatter (`name`, `description`, `license`), so no agent-specific metadata file is required. `skill.yaml` is included only as a Muse adapter.

Rules are graded `MUST` / `SHOULD` / `MAY`. `MUST` is a hard rule. `SHOULD` is the default. `MAY` is adjustable. Humanlike operation is the default; the behavioral parameters in `references/interaction.md` are reference ranges, not a verified safety standard.

## Limits

This skill has not been tested for compatibility on live platforms. Its rules are design judgments, not measured platform results.

## License

MIT. See `LICENSE`.
