# script-or-click

A Claude Code skill that asks one question before you write a script: **is the manual path actually shorter?**

> Scripts are debugged iteratively. Every iteration costs: write → run → read error → fix → repeat. When the manual path is short, this loop costs more than just doing the thing.

## The decision rule

Sketch the manual path first. Then:

| Manual effort | Verdict |
|---|---|
| 1 screen, ≤ 20 keystrokes/clicks | Do it manually. No script. |
| 2 screens, ≤ 10 keystrokes/clicks each | Do it manually. No script. |
| Repetitive across 3+ records or rows | Script is justified. |
| Requires logic, conditionals, or lookups | Script is justified. |
| Needs to run on a schedule or trigger | Script is justified. |
| Will need to run again in the future | Script is justified. |

**Default to manual when in doubt.** The debug-loop overhead is real.

## Why this exists

AI coding assistants default to writing scripts. It's what they're trained to do — and it's the right move for half of all tasks. The other half are 30-second config changes that turn into 45-minute debugging sessions because nobody asked the cheaper question first.

This skill enforces the question. Every time the assistant is about to propose a script, it sketches the manual path, applies the rule above, and only proceeds with the script if the rule says so.

## Install

Drop the folder into your `~/.claude/skills/` directory:

```bash
cd ~/.claude/skills
git clone https://github.com/joec8125-alt/script-or-click.git
```

Or symlink from a development location.

The skill is auto-discovered by Claude Code on next session start.

## Use

The skill triggers on phrases like:

- "Write a script to..."
- "Automate this..."
- "Can you write a PowerShell to..."
- "Script that handles..."

It also self-triggers when Claude is about to propose a script for a small task. The skill produces a brief manual-vs-script verdict before any code is written.

## Designed for

- Microsoft Power Platform admin work (the original use case — Dataverse, Power Pages, Power Apps)
- Azure / SharePoint / Microsoft 365 admin tasks
- Cloud console work (AWS, GCP) where one-click changes are tempting to over-automate
- Any browser-based admin tool where the friction of opening 7 browser tabs to debug a script outweighs the friction of clicking through the UI 6 times

The rule is general; the examples in `SKILL.md` are Microsoft-flavored because that's where it was forged.

## What this skill is NOT

- Not anti-automation. Three of the six rules in the table say "script it." The skill is anti-PREMATURE-automation.
- Not a project planner. It evaluates one task at a time.
- Not a substitute for engineering judgment on complex builds. For greenfield system design, the rule doesn't apply — that's always automation.

## License

MIT. See `LICENSE`.

## Author

Joe Cameron — joe-cameron-leadership.netlify.app
