---
name: over-and-out
description: Close a Claude Code session with nothing lost - session log, live context file, boot digest, task board, memory, continuation event, commit + push, short report. Use when the user says "over and out", "wrap up", "close the session", "end session", "done for today", or otherwise signals they are finished.
---

# over-and-out

The human closes the window and loses nothing: no decision, lesson, open thread or uncommitted work. Run the steps in order.

## Adapt these paths first

The skill assumes a markdown knowledge base kept in git. Replace the placeholders once:

| Placeholder | What it is |
|---|---|
| `<vault>` | Repo root of the knowledge base, e.g. `~/brain` |
| `<vault>/sessions/` | One markdown log per session |
| `<vault>/context/working.md` | The LIVE "what's going on" file the next session reads first |
| `<vault>/context/boot-digest.md` | Compressed working.md, injected at session start by a hook (no hook yet? skip step 3b) |
| `<vault>/context/shipped-log.md` | Where finished items retire to. Never loaded at start, only searched |
| `<vault>/memory/decisions.md` | Durable choices, each with its why |
| Lessons | Claude Code's auto memory (on by default, stored on this machine only), or a file in the vault such as `memory/feedback.md` if you want them in git. Pick one |
| Task board | Wherever the human plans from - Notion, Linear, a markdown file |

**Trivial session** (no work, no decision, nothing learned; prove it with step 1, not from memory): skip the log. Never skip step 4. If working.md changed at all, do 3b.

## 1. Review
```bash
cd <vault> && date +%Y-%m-%d && git status --short && git log --oneline -8
```
List what was done, decided, learned, and what is still open.

## 2. Session log
- **First, save anything that exists only in chat** (subagent output, drafts, analyses) to a file. The log links to it, never replaces it.
- Write `<vault>/sessions/YYYY-MM-DD-topic-slug.md`: description, key actions (with links/commits), decisions + why, open items. Same day + same topic: append.
- New output the human may reopen by link (page, site, dashboard, finished file): add it to whatever links index they keep.

## 3. working.md - update and retire
working.md is live state, **40KB at most**. Update focus, open threads, next actions. Then sweep:
- Done and stable, superseded, or older than ~14 days: move **verbatim** to `shipped-log.md` under `## Retired YYYY-MM-DD`. Never delete.
- An open ask inside a retiring item: lift it into Next Actions first.
- Keep ~4 weeks of recent decisions.

The cap is absolute on purpose. Without one, this file reached 118KB and was paid for at every session start.

### 3b. Boot digest - after any change to working.md
Rewrite `boot-digest.md` **from scratch, 14KB at most**, once working.md is final. A stale digest means the next session starts on old facts.
- Verbatim: links, paths, IDs, numbers, dates, hashes, quotes from the human. Near-full: open items, next actions, money.
- Drop: implementation detail, anything retired. Nothing that isn't in working.md.
- Footer: a one-sentence stamp, overwritten each time.

## 4. Task board - never skipped
**Close first.** Query the open rows this session touched. Finished: mark done, with one line of evidence.

**Then route what is still open:**

| What | Where |
|---|---|
| A task blocked on the human (decision, approval, money) | Board, assigned to the human |
| A task for the assistant or a specialist agent | Board, assigned to that agent |
| A follow-up the assistant checks itself (a reply, a payment, a run) | working.md, with a check date |
| A reminder for the human on a date | Their calendar |
| A question that blocks nothing | Ask in chat |

Write the why and what "done" looks like into each task. Update an existing task, don't duplicate. Board unreachable: say so and keep the tasks in working.md.

## 5. Memory - only if something was learned or decided
- **Lesson or correction**: the lessons place you picked above, with the why. Search first and update the existing entry; add a new one only if none fits. With auto memory, keep the `MEMORY.md` index under 200 lines / 25KB - past that it is cut off at load.
- **Durable decision**: `memory/decisions.md`, with the why.
- **Third time for the same pattern**: promote it now to the core instructions (CLAUDE.md).

Nothing new is a valid answer. Don't invent lessons.

## 6. Closing mid-work - schedule the continuation
Skip only if the work is finished or the human says there's no need.
1. Agree when, or pick the next free slot and say so.
2. Calendar event titled `Continue: <topic>`.
3. Its description is the prompt to paste to resume, readable with zero context: what to open, where we stopped, what's next.
4. Same prompt at the top of the log's open items.

## 7. Commit + push
Read `git status --short`. Commit only this session's files, by explicit path - another session may be working in the same repo, and a push may deploy.
```bash
git add <new files only>
git commit <explicit paths> -m "Session close: <topic>"; git pull --rebase --autostash origin main; git push origin main
```
`;` and not `&&`: if an auto-commit already ran, `git commit` fails with "nothing to commit", and the push still has to run. Push fails: pull, retry, then report it. Never `git add -A`, never force-push, never commit secrets.

## 8. Verify, then report
```bash
git fetch -q origin; git status -sb | head; [ context/working.md -nt context/boot-digest.md ] && echo "DIGEST STALE"; wc -c context/working.md context/boot-digest.md
```
None of this session's files uncommitted, not ahead of origin, digest not stale, both files under cap. Otherwise fix it first.

Tell the human only: what is still open, what is waiting on them (with links), and anything that failed or was skipped. No list of what was saved. Nothing in any of the three: "Saved and pushed, nothing open."
