# next-skill

A Claude Code skill that reads `AI-NOTES.md` and tells you where you stopped, what to do first and what to check.

It is half of a pair: [save-progress-skill](https://github.com/ikeawesom/save-progress-skill) writes the `AI-NOTES.md` that this skill reads.

## Example

An illustration, not a recorded session.

```text
You: /next

Claude: Where we stopped: Monday to Wednesday dinners are planned.
Do first: pick Thursday, then Friday.
To check: is there still rice at home?
Do you want to start on the first step?
```

## What it does

- Reads `AI-NOTES.md` in your project folder.
- Checks that files named in the notes exist, and says what does not match.
- Tells you where you stopped, what to do first and what to check.
- Only reads. It changes no file and waits for your answer before starting work.

## Install

### Option 1: ask Claude Code

Paste this into Claude Code:

```text
Install the next skill for me.

1. Fetch https://raw.githubusercontent.com/ikeawesom/next-skill/main/skills/next/SKILL.md exactly as it is, and show me what it says.
2. If I already have a skill called next, stop and tell me. Don't overwrite it.
3. Wait for my OK, then save it as ~/.claude/skills/next/SKILL.md
```

### Option 2: by hand

macOS or Linux:

```bash
git clone https://github.com/ikeawesom/next-skill.git
mkdir -p ~/.claude/skills
if [ -e ~/.claude/skills/next ]; then echo "next already exists - nothing copied"; else cp -R next-skill/skills/next ~/.claude/skills/next; fi
```

Windows PowerShell:

```powershell
git clone https://github.com/ikeawesom/next-skill.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
if (Test-Path "$HOME\.claude\skills\next") { "next already exists - nothing copied" } else { Copy-Item -Recurse next-skill\skills\next "$HOME\.claude\skills\next" }
```

Then start a new Claude Code session.

The [Core pack](https://github.com/ikeawesom/core-pack) has a skill with the same name, so install either this single skill or Core, not both. This save-progress and next pair uses `AI-NOTES.md`; the Core versions use `PROMPT.md` and other files.

## Use

Open Claude Code in your project folder and type `/next`. You need notes first: make them with [save-progress-skill](https://github.com/ikeawesom/save-progress-skill).

## Update

Paste this into Claude Code:

```text
Fetch https://raw.githubusercontent.com/ikeawesom/next-skill/main/skills/next/SKILL.md and show me how it differs from my ~/.claude/skills/next/SKILL.md. Wait for my OK before you replace it.
```

Or by hand: run `git pull` in your `next-skill` folder, move your old `~/.claude/skills/next` folder somewhere outside `~/.claude/skills` as a backup, then run the copy command again.

## Uninstall

Delete the folder `~/.claude/skills/next`. Your `AI-NOTES.md` files stay where they are.

## Works with

Claude Code. Pairs with [save-progress-skill](https://github.com/ikeawesom/save-progress-skill).

## Limits

- It only knows what is in `AI-NOTES.md`. Old notes can mislead, so fix or delete anything that changed.
- It runs only when you type `/next`.

## Licence

Free to use for your own projects, including paid client work, but not to resell or share again - see [LICENSE](LICENSE).

Made by Ike Lim - ikelim.dev
