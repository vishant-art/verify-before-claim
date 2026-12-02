# verify-before-claim

Before saying anything is done, link each claim to proof from this session and mark the rest "not checked".

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/verify-before-claim ~/.claude/skills/verify-before-claim
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

Nothing to install.

## First run

At the end of any task, say to Claude: "Before you tell me it's done, run verify-before-claim on your report."

You should see the question restated, a table of each claim with its evidence and a status (Verified, Partly checked, Not checked, Unknown), and a rewritten report with the unchecked items listed separately.

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
