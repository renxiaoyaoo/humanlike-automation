# Sources

SKILL.md carries no source list. Read this file only when checking where a rule came from.

## External sources

- How to Make Browser Automation Human-Like, webbrowserbot.com. Timing 1 to 4 seconds, typing delay near 80 milliseconds, occasional 5 to 15 second pauses, Bezier mouse paths, fingerprint consistency, proxy rotation, persistent cookies, varied navigation.

- Simulating Behavioral Biometrics, simpleprog.com. Heavy-tailed inter-key gaps near 60 to 110 milliseconds, Bezier mouse moves of 400 to 900 milliseconds with overshoot, scroll bursts, dwell time proportional to content, and the cost of over-perfection. Dwell, scroll and navigation shape matter more than perfect keystroke timing on short forms.

- humanlike-browse, simplexai-labs/linger, version 1.2.1. Route choice between a plain page read and a zero-CDP signed-in browser, home page entry, site controls only, never build a URL, write checks, and report a blocker.

- Behavioral Session Trees, proxied.com. A real session is a branching tree with backtracks, comparisons and dead ends, not a straight line to the target.

## Own summary

- The author's unified automation rules. Own login and device only, read first, write least with confirmation, files stay on the user's computer, missing input means no start, stop and report on a problem, account safety first.

## Operational references in this skill

- interaction.md, browser and App differences, wait budgets, quantitative ranges, platform notes and checklists. Its behavioral parameters are reference ranges, not a verified safety standard.

## Limits

- This skill has not been tested for compatibility on live platforms. Its scores and rules are design judgments, not measured platform results.
