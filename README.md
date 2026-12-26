# next-skill

An AI skill that reads `AI-NOTES.md` and tells you where you stopped, what to do first and what to check.

It is half of a pair: [save-progress-skill](https://github.com/ikeawesom/save-progress-skill) writes the `AI-NOTES.md` that this skill reads.

## Example

An illustration, not a recorded session.

```text
You: /next

AI: Where we stopped: Monday to Wednesday dinners are planned.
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

### Option 1: ask your AI

Paste this into your AI tool:

```text
Install the next skill for me.

1. Download https://raw.githubusercontent.com/ikeawesom/next-skill/main/skills/next/SKILL.md exactly as it is, and show me what it says.
2. Pick the skills folder for the tool you are: Claude Code uses ~/.claude/skills/. Codex, Cursor, Antigravity and Gemini CLI use ~/.agents/skills/. If you are something else, stop and ask me.
3. If that folder already has a skill called next, stop and tell me. Don't overwrite it.
4. Wait for my OK, then save it as next/SKILL.md inside that folder.
5. Check that it worked, and tell me how to run it and if I need to restart.
```

### Option 2: by hand

| Tool | Skills folder |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex, Cursor, Antigravity CLI, Gemini CLI | `~/.agents/skills/` |

macOS or Linux:

```bash
# Claude Code. For Codex, Cursor, Antigravity CLI or Gemini CLI use: skills="$HOME/.agents/skills"
skills="$HOME/.claude/skills"
git clone https://github.com/ikeawesom/next-skill.git
mkdir -p "$skills"
if [ -e "$skills/next" ]; then echo "next already exists - nothing copied"; else cp -R next-skill/skills/next "$skills/next"; fi
```

Windows PowerShell:

```powershell
# Claude Code. For Codex, Cursor, Antigravity CLI or Gemini CLI use: $skills = "$HOME\.agents\skills"
$skills = "$HOME\.claude\skills"
git clone https://github.com/ikeawesom/next-skill.git
New-Item -ItemType Directory -Force $skills | Out-Null
if (Test-Path "$skills\next") { "next already exists - nothing copied" } else { Copy-Item -Recurse next-skill\skills\next "$skills\next" }
```

Then start a new session. If the skill does not show up, restart the tool.

### Option 3: any chatbot

Open [SKILL.md](skills/next/SKILL.md), copy everything below the second `---` line, and paste it into ChatGPT, Gemini, Claude.ai or another AI chatbot. It cannot read or write files in a chat window. You can still paste your notes in, and it tells you where you stopped, what to do first and what to check.

The [Core pack](https://github.com/ikeawesom/core-pack) has a skill with the same name, so install either this single skill or Core, not both. This save-progress and next pair uses `AI-NOTES.md`; the Core versions use `PROMPT.md` and other files.

## Use

Open your AI tool in your project folder and run it, or ask where you stopped.

| Tool | How to run it |
|---|---|
| Claude Code | `/next` |
| Codex | `$next`, or pick it from `/skills` |
| Cursor | type `/`, then pick `next` |
| Antigravity CLI | `/next` |
| Gemini CLI | ask for the next skill by name |

You need notes first: make them with [save-progress-skill](https://github.com/ikeawesom/save-progress-skill).

## Update

Paste this into your AI tool:

```text
Download https://raw.githubusercontent.com/ikeawesom/next-skill/main/skills/next/SKILL.md and show me how it differs from my installed next skill (Claude Code: ~/.claude/skills/next/SKILL.md. Codex, Cursor, Antigravity and Gemini CLI: ~/.agents/skills/next/SKILL.md). Wait for my OK before you replace it.
```

Or by hand: run `git pull` in your `next-skill` folder, move your old `next` folder out of your skills folder to somewhere safe as a backup, then run the copy command again.

## Uninstall

Delete the folder `next` from your skills folder (`~/.claude/skills/next` or `~/.agents/skills/next`). Your `AI-NOTES.md` files stay where they are.

## Works with

| Tool | Status |
|---|---|
| Claude Code | Tested - see CHANGELOG |
| Codex | Should work - follows its published skills format, not tested yet |
| Cursor | Should work - follows its published skills format, not tested yet |
| Antigravity CLI | Should work - follows its published skills format, not tested yet |
| Gemini CLI | Should work - follows its published skills format, not tested yet |
| Any chatbot (pasted text) | Partly - cannot read files, so you paste the notes in. Not tested yet |

Pairs with [save-progress-skill](https://github.com/ikeawesom/save-progress-skill).

## Limits

- It only knows what is in `AI-NOTES.md`. Old notes can mislead, so fix or delete anything that changed.
- It is meant to run only when you ask for it by name or ask where you stopped.

## Licence

Free to use for your own projects, including paid client work, but not to resell or share again - see [LICENSE](LICENSE).

Made by Ike Lim - ikelim.dev
