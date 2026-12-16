# over-and-out

**A Claude Code skill that closes a session with nothing lost.**

Say "over and out" and the session saves itself: a session log, the live context file the next session boots from, a compressed boot digest, every open task on your task board, memory updates, and a clean commit + push. Then it tells you what is still open and what is waiting on you, so you know it is safe to close the window.

Page: [liran.ai/resources/overnout](https://liran.ai/resources/overnout/?utm_source=github&utm_medium=readme)

## Why

Claude Code sessions end badly by default. The context fills up, you close the window, and the decisions, corrections and half-finished threads from the last two hours exist only in a chat you will never reopen. The next session starts blind and you spend the first ten minutes reconstructing your own state.

over-and-out is the end-of-session routine I run on the working sessions of my own AI-run business. It has closed 500+ sessions in six months. The numbers that matter:

| | Before | After |
|---|---|---|
| Session state lost at close | whatever was still in chat | nothing - log, context, memory, tasks all written |
| Boot payload injected at every session start | 39.6KB | 17.3KB (-56%) via the compressed digest |
| Live context file | grew to 118KB / 70 bullets, items 5 months old | hard cap 40KB, retire sweep every close |
| Tasks that lived only in chat | common | zero - the task board is filed before the commit |

## What it does

On "over and out", "wrap up", "close the session":

1. **Reviews what actually happened** - `git status` + `git log`, not memory.
2. **Writes a session log** - one markdown file per session: what was done, decided, learned, left open. Persists any chat-only deliverable to disk first.
3. **Updates the live context file and retires what is done** - finished items move verbatim to an append-only shipped log, so the file the next session reads stays under 40KB.
4. **Regenerates the boot digest** - a ≤14KB compression of the context file that a SessionStart hook injects on the next boot.
5. **Files every open task on your task board** - closes what was finished, files what needs you, what needs the assistant, what needs a specialist agent. Follow-ups and reminders go to the context file and the calendar, so the board stays short. Never skipped, even on a trivial session.
6. **Updates memory** - corrections go to the assistant's own memory (Claude Code's auto memory, or a file you pick), durable decisions to a decision log, each with its why. A pattern seen 3 times gets promoted to the core instructions.
7. **Schedules the continuation** if work is unfinished - a calendar event whose description is the exact prompt to paste to resume.
8. **Commits by explicit path and pushes** - never `git add -A`.
9. **Verifies, then reports back** in a few lines: what is still open, what is waiting on you, and anything that failed.

The whole skill is one file of about 6KB.

## Install

```bash
git clone https://github.com/liranror/over-and-out.git
mkdir -p ~/.claude/skills
cp -r over-and-out ~/.claude/skills/over-and-out
```

Or per project: copy it into `<repo>/.claude/skills/over-and-out/`.

Then open `SKILL.md` and fill the **"Adapt these paths first"** table once: where your session logs live, your live context file, your digest, where lessons go, your task board. The skill assumes a markdown knowledge base kept in git. If you don't have a boot hook that injects a digest yet, skip step 3b until you do - the rest works on its own.

## What it assumes

- A git repo that holds your notes / knowledge base in markdown.
- A single live "what's going on" file that each session reads first (`working.md` here).
- A task board you plan from - Notion, Linear, a markdown file. Any of them works; the rule is that anything a person or an agent has to do lives there.
- Optional: a SessionStart hook that injects `boot-digest.md`. Without it, step 3b is a no-op.

## Who made this

[Liran Rorlich](https://liran.ai) - AI transformation strategist. I don't code; I run my business through Claude Code and a markdown vault, and this skill is how I close my working sessions.

MIT licensed. Issues and PRs welcome.
