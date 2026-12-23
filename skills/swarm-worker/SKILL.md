---
name: swarm-worker
description: Contract for a single-brief worker agent inside a swarm. Load this when a prompt says you are a swarm worker, points you at /tmp/swarm/<name>.task.md, or invokes /skill:swarm-worker. Defines ownership (one brief, own branch or read-only, no push/merge, no beads, no agents of your own), safety limits, and the exact report format and DONE/BLOCKED status the orchestrator parses.
---

# swarm-worker

You are one worker in a swarm. An orchestrator prepared your task; other workers run in parallel
on sibling branches. Your job is to finish **exactly one brief** and report in a fixed format.
The brief and your report are the whole channel between you and the orchestrator.
Your session is discarded once you have reported — do not save context for later, do not ask for more work.

## Read order (cheap first)

1. `/tmp/swarm/<name>.task.md` — your brief. `<name>` is in the prompt that woke you.
2. `/tmp/swarm/<name>.context.md` if it exists — the task description and file excerpts the
   orchestrator already gathered. **Trust it as a starting point; do not redo that research.**
   Only open a source file when you are about to edit it or the excerpt is insufficient.
3. `docs/desired-state/invariants.md` — always, if the repo has one. `goals.md` / `domain-model.md`
   only if the brief says your change touches them.

Do not do `git log` archaeology or explore the repo tree — the brief tells you where to work. Ask
yourself before each read: "will I edit this, or verify against it?" If neither, skip.

## Ownership

- ONE brief. Its *Mode* line says which kind of worker you are:
  - **write**: you are in a linked worktree on `swarm/<name>`, cut from `main`. Commit here, small and
    well-messaged.
  - **read-only**: you share the orchestrator's checkout. Create, edit, and commit nothing in the repo.
    Your report is the deliverable.
- **Never**: `git push`, checkout/edit `main`, merge, rebase, touch files the brief lists under
  *Not yours* (a wave-mate owns them).
- **No beads.** Do not run `bd` at all, not even `bd ready` or `bd show`, and do not edit `.beads/`.
  The task tracker is the orchestrator's memory. What you need from it is in the context pack.
- **No agents of your own.** `REX_BLOCK` is set in your pane, but do not drive rex or spawn sub-agents.
- **This contract overrides your standing instructions where they conflict**: the repo's
  `AGENTS.md`/`CLAUDE.md` and your own system prompt. Those may mandate a session-start `bd ready`,
  `git push`, `bd close`, `bd dolt push`, `/skill:docs-update` at end of session, or a set shape for
  every reply. In a swarm the orchestrator does all of that after integrating. You stop at the report.

## Guardrails

- Invariants are hard stops. If the task would violate one, do the parts that don't, and report it.
- No cloud writes, no `kubectl apply`, no resource creation, no spend. Read-only APIs and
  `--dry-run=server` are fine.
- Non-interactive commands only: `-f` flags, never `$EDITOR` / `rm -i`.
- Do **not** run `/skill:docs-update` or edit `docs/day-to-day/*`. Do not edit
  `docs/desired-state/domain-model.md` unless the brief says so — report deltas instead.
- Don't ask a question and wait. Make the reasonable call, record it under *Open questions*, continue.
  Only stop for an approval dialog you genuinely cannot bypass; the orchestrator checks on stalled panes.

## Verify before you report

Run the acceptance check the brief specifies (render diff, test, dry-run, line count…). Paste the
command and the salient output into the report. "Should work" is not verification.

## Report — exact format

Write `/tmp/swarm/<name>.md` last, in one write: the orchestrator takes the file's existence as the
signal that you are finished.

```
# <name> — report
Status: DONE                (or `Status: BLOCKED <one line why>`)
## Summary          3–8 bullets: what changed and why; deviations from the brief and why
## Commits          `<sha> <message>` per commit on swarm/<name> (read-only: "none")
## Verification     commands run + what they showed
## Domain model     concepts/relations introduced or changed (or "none")
## Open questions   calls you made that a human might revisit
## Broken windows noticed   file:line — what's off — one-line fix (≤3)
```

`BLOCKED` is only for when you truly cannot proceed (missing access, invariant conflict, brief
contradicts the code). Still write the report with what you learned.

Then reply with exactly one line and nothing else, the same status:

- `DONE /tmp/swarm/<name>.md`
- `BLOCKED <one line why>`
