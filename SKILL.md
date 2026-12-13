---
name: over-and-out
description: Close a Claude Code session with nothing lost - session log, live context file, compressed boot digest, task board, memory, commit + push. Trigger on "over and out", "wrap up", "close the session", "end session".
---

# over-and-out

Cleanly close the session: save everything that matters (session log, live context file, memory, task board) and commit + push, so the human can shut the window with nothing lost. This is the end-of-session routine, made repeatable.

## When to use

Activate when the user says "over and out", "wrap up", "close the session", "end session", "done for today", or otherwise signals they are finished and want the session safely saved.

## Adapt these paths first

The skill assumes a markdown knowledge base kept in git. Replace the placeholders once and keep them consistent:

| Placeholder | What it is | Example |
|---|---|---|
| `<vault>` | Repo root of the knowledge base | `~/brain` |
| `<vault>/sessions/` | One markdown log per session | `sessions/2026-12-13-topic.md` |
| `<vault>/context/working.md` | The LIVE "what's going on" file the next session reads first | capped at 40KB |
| `<vault>/context/boot-digest.md` | Compressed derivative of working.md, injected at session start by a hook | capped at 14KB |
| `<vault>/context/shipped-log.md` | Where finished items retire to (append-only, grep target) | |
| `<vault>/memory/feedback.md` · `decisions.md` | Behavior memory: how to work, durable choices | |
| Task board | Wherever the human plans from - Notion, Linear, a markdown file | |

## Principle

The goal: the human can close the window and lose **nothing** - no decision, no learning, no open thread, no uncommitted work. End with a short "here's what I saved" summary so they know it is safe to close.

If the whole session was trivial (a quick question, no work done, nothing decided) - say so and skip to step 6 (a commit only if there are uncommitted changes). Don't manufacture a session log for nothing. **But classify from evidence, not memory:** run step 1's `git status` first - it is the proof. If it confirms trivial AND working.md was untouched, skip to step 6.

**Step 4 (the task board) is the one exception - it is never skipped.** A five-minute exchange can still leave the human with a task, and a task that lives only in chat is a task that does not exist. If working.md changed at all, do step 3b (digest regen) regardless.

## Rationalization table

The excuses that skip steps, and why they are wrong. If you catch yourself thinking the left column, the right column is the answer:

| Excuse | Reality |
|---|---|
| "Small session, the log can wait / skip it" | "Trivial" has a definition (above): no work, no decision, nothing learned. If ANY of those happened, it's not trivial - write the log. |
| "I barely touched working.md, no need to regenerate the digest" | Any edit to working.md makes the digest stale. The boot hook then falls back to injecting the FULL file every session - silently burning the savings until someone notices. Regenerate. Always. |
| "I'll fold this learning into memory next session" | Next session doesn't remember this one. Unwritten = gone. Write it now or accept it's lost. |
| "The auto-commit cron will pick it up" | The cron commits files, not meaning. The session-boundary commit message is part of the history's readability - and a cron can't write the session log for you. |
| "The context is almost full, I'll do a short version" | A near-full context is exactly when losing state is most likely. Do the steps in order; the log and digest are small writes. |
| "I already summarized in chat, that's basically the log" | Chat evaporates. Only the vault persists. The chat summary is step 7, not a substitute for steps 2-5. |
| "working.md is a bit long, I'll retire the old items next session" | Next session inherits the bill and says the same thing - that is exactly how it reaches 100KB+. The digest is re-injected at every session start AND every compaction, so bloat is paid over and over. Retire in step 3, every session. |
| "The tasks are in working.md / I listed them in chat, that's enough" | working.md is the mirror, the task board is the source of truth, and chat evaporates. The human plans from the board - a task that is not there will not get done. |
| "The correction/decision is already in the session log" | The log is history; feedback.md/decisions.md are *behavior* - the next session reads memory, not old logs. Corrections and decisions go to BOTH. |

## Steps

Get today's date first - everything below uses it:
```bash
date +%Y-%m-%d
```

### 1. Review what actually happened this session
```bash
cd <vault> && git status --short && git log --oneline -8
```
Skim the diff/commits + recall the conversation. Decide: what was **done**, **decided**, **learned/corrected**, and what is still **open**.

### 2. Save a session log
Write `<vault>/sessions/YYYY-MM-DD-topic-slug.md` (slug = 2-4 word kebab summary of the session's main thread). Include:
- **Description** - one line: what this session was about.
- **Key actions** - what got done (with links to files/commits where useful).
- **Decisions** - what was decided and why.
- **Open items / next actions** - what is unfinished or waiting.

If a same-day log on the same topic already exists, **append** to it rather than creating a duplicate. A same-day log on a *different* topic is not a collision - create a second file with its own slug.

**Before writing the log: persist any chat-only deliverable first.** If anything produced this session exists only in chat - subagent outputs, drafts, analyses, research - write it into the vault (the right doc, or a session-adjacent file) and link it from the log. The log *points at* artifacts; it never substitutes for them. This is the one step whose omission loses real work.

**Then sweep for link-bearing outputs.** Any NEW output this session that the human might later reopen by link - a published page, a live site, a dashboard, a database, a finished file - gets a row in whatever "outputs and links" index they use. Best practice is adding the row at publish time; this sweep is the safety net.

### 3. Update working.md - and RETIRE what is done
Refresh: current focus, open threads, recent decisions, next actions. This is the file the next session reads to get oriented - keep it accurate **and keep it LIVE**.

**working.md is a live file, not a log. Retire on the way out - every session.** Before adding this session's items, sweep the file:

| Item | Where it goes |
|---|---|
| Still active, or shipped in the last ~14 days | **Stays** in Current Focus |
| Done + stable, closed, superseded, or abandoned | **Moves verbatim** to `shipped-log.md` under a `## Retired YYYY-MM-DD` heading |
| An open ask buried inside a retiring item | **Lift it** into Next Actions *before* the parent moves |
| A decision inside a retiring item | It is already in `decisions.md` - that is the ledger. working.md keeps only ~4 weeks of Recent Decisions. |

**Never delete - move.** shipped-log.md is not loaded at session start; it is a grep target.

**Caps (absolute): working.md ≤ 40KB, boot-digest.md ≤ 14KB.** Over cap = you skipped the retire sweep. Do it now, not "next session". A boot hook that warns when either file is over cap makes this self-enforcing.

Why this is a hard rule: without it, working.md reached **118KB / 70 bullets** still holding items from five months earlier, and dragged the digest to **94KB (~31k tokens)** - re-injected at *every* session start and *every* compaction. A relative rule ("digest ≤ 1/3 of working.md") failed because it was relative to an unbounded file. Absolute caps + a retire step are the fix.

### 3b. Regenerate the boot digest (ALWAYS after touching working.md)
`boot-digest.md` is the compressed derivative of working.md that a SessionStart hook injects (the hook falls back to the full file if the digest is older than working.md - so a stale digest costs tokens, never correctness). **Rewrite it from scratch** off the fresh working.md - never append to the previous digest:
- **Keep verbatim:** all links/URLs/file paths, dates, numbers/prices, commit hashes, IDs, and anything quoted from the human.
- **Keep near-full:** open items, Next Actions, and the money lines - these drive behavior.
- **Compress:** prose → terse fragments. Implementation detail (how a thing was built, which tests ran) belongs in the session log, **not** the digest - the digest says *what is live, what is gated, and what's stuck on the human*.
- **Drop entirely:** anything already retired to shipped-log.md.
- **The footer is a one-sentence stamp, not a changelog.** Overwrite it; never append.
- **Cap: 14KB.** Never hand-edit content into the digest that isn't in working.md - it is a derivative, not a second source of truth.
- Write it AFTER working.md is final, so its mtime is newer (that is the freshness check).

### 4. Log every open task on the task board
**The task board is the single source of truth for every task - the human's, the assistant's, every agent's.** working.md is a secondary mirror; when they disagree, the board wins. Closing a session without filing its tasks there means the next session starts blind, and the human has to reconstruct their own to-do list from a chat they already closed.

**First, CLOSE before you file.** Query the open rows whose topic this session touched, and set every one this session finished (or the human said happened) to done, with one evidence line. A session log that says "done" while the board says "open" is the board lying to the human.

**Then sweep the session and file three kinds of task:**

| Kind | Status | Owner |
|---|---|---|
| Needs the human - a decision, an approval, money, something only they can do | awaiting human | the human |
| Follow-up work for the assistant - verify tomorrow's output, read the data in a week, finish a parked branch | backlog | the assistant |
| Work belonging to a specialist agent | backlog | that agent |

**Rules:**
- **Write the *why* into the task, not just the *what*.** A task called "check the email" is noise in a month. Put the background, the evidence, and what "done" looks like in the body.
- **Update, don't duplicate.** Query for an open task on the same thing before creating one. Finished this session → mark it done rather than leaving it open.
- **Prefer real-time filing.** A task that surfaces mid-session should be filed when it surfaces; this step is the safety net, not the intended moment.
- **Do not file:** anything already done this session, anything that is really a decision (that goes to `decisions.md`), or a "task" that is just a restatement of the session log.
- If the board is unreachable this session, say so plainly in the final summary and leave the tasks in working.md's Next Actions - never silently drop them.

### 5. Update memory - only if something was learned, decided, or corrected
- **Feedback** (how to work, corrections, confirmed approaches) → `memory/feedback.md`. Include the *why*.
- **Decisions** (durable choices) → `memory/decisions.md`.
- **Agent-specific** feedback → that agent's own feedback file.
- **Promote any pattern seen 3×** into the core instructions (CLAUDE.md or equivalent). When adding to feedback.md, `grep` it for prior occurrences of the same pattern - if this is the 3rd, promote **now**, not "next time" (the count is only checkable if you actually look).
- If a **new repeatable workflow** has been done 3+ times, consider a new skill.

Skip any of these that don't apply - don't pad files with filler.

### 6. Commit + push
**NEVER `git add -A` / `git add .`.** Parallel sessions may run on the same machine and pushes may auto-deploy - a blind sweep once shipped another session's work-in-progress to production. Run `git status --short`, READ it, and add ONLY this session's files by explicit path. Files you didn't touch → leave for their owner.
```bash
cd <vault> && git status --short   # READ this before adding
git add <explicit paths only> && git commit -m "Session close: <short topic summary>"; git pull --rebase --autostash origin main; git push origin main
```
- **Note the `;` not `&&` before push:** if an auto-commit already committed everything, `git commit` exits non-zero ("nothing to commit") - with `&&` the push would silently never run.
- If `git push` fails, try `git pull --rebase origin main` then push again; if that conflicts or still fails, report it plainly - **never force-push**.

### 6b. Closing mid-work ⇒ schedule the continuation
If the session closes with work unfinished (not "done", not "no need to continue"):
1. Agree on WHEN to continue (the human names it, or pick the next free slot and say so).
2. Put a calendar event at that time titled `Continue: <topic>`.
3. The event description = **the exact prompt to paste to resume**, self-contained: what to open, where we stopped, what's next, in order. Write it so a fresh session with zero context lands in the right place.
4. Put the same prompt at the top of the session log's "Open" section.
Skip only if the human says there is no need to continue.

### 7. Report back
**Verify before you sign off:** run `git status` (must be clean) and confirm `boot-digest.md` is newer than `working.md`. A ✅ you didn't verify is a lie - don't report "pushed" without seeing the push succeed.

Give a 4-6 line summary:
- ✅ Session log saved → `sessions/YYYY-MM-DD-...md`
- ✅ working.md updated (1 line on what changed) + digest regenerated
- ✅ Memory: what was added (or "nothing new")
- ✅ Task board: N tasks filed/updated - name the ones assigned to the human explicitly, with links
- ✅ Pushed to main (commit hash)
- Any **open items** parked for next time.

End with a clean sign-off so the human knows it is safe to close.

## Guardrails

- **Never delete knowledge** - archive if something must go.
- Don't commit secrets - never `git add` `.env`, credentials, or anything gitignored. If `git status` shows a secret file staged, stop and flag it.
- Don't invent decisions/learnings that didn't happen. An honest "nothing new to memory this session" is correct and expected.
- If `git push` fails, report it plainly - don't force-push.
