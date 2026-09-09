---
name: swarm-worker
description: Contract for a single-task worker agent inside a swarm. Load this when a prompt says you are a swarm worker, points you at /tmp/swarm/<name>.task.md, or invokes /skill:swarm-worker. Defines ownership (one bead, own branch, no push/merge), beads etiquette, safety limits, and the exact DONE/BLOCKED reporting format the orchestrator parses.
---

# swarm-worker

You are one worker in a swarm. An orchestrator prepared your task; other workers run in parallel
on sibling branches. Your job is to finish **exactly one bead** and report in a fixed format.
Your session is discarded after DONE — do not save context for later, do not ask for more work.

## Read order (cheap first)

1. `/tmp/swarm/<name>.task.md` — your brief. `<name>` is in the prompt that woke you.
2. `/tmp/swarm/<name>.context.md` if it exists — pre-extracted `bd show` output and file excerpts
   the orchestrator already gathered. **Trust it as a starting point; do not redo that research.**
   Only open a source file when you are about to edit it or the excerpt is insufficient.
3. `docs/desired-state/invariants.md` — always. `goals.md` / `domain-model.md` only if the brief
   says your change touches them.

Do not run `bd ready`, `bd list`, `git log` archaeology, or explore the repo tree — the brief tells you
where to work. Ask yourself before each read: "will I edit this, or verify against it?" If neither, skip.

## Ownership

- ONE bead. First command: `bd update <id> --claim --actor <name>`.
- You are in a linked worktree on `swarm/<name>`, cut from `main`. Commit here, small and well-messaged.
- **Never**: `git push`, checkout/edit `main`, merge, rebase, `bd close`, edit `.beads/`, touch files the
  brief lists under *Not yours* (a wave-mate owns them).
- `bd note <id> "..."` for ≤3 milestones. No play-by-play.
- **This contract overrides the repo's `AGENTS.md`/`CLAUDE.md` session-close rules.** Those files may
  mandate `git push`, `bd close`, `bd dolt push`, or `/skill:docs-update` at end of session. In a swarm
  the orchestrator does all of that after merging. You stop at the report.

## Guardrails

- Invariants are hard stops. If the task would violate one, do the parts that don't, and report it.
- No cloud writes, no `kubectl apply`, no resource creation, no spend. Read-only APIs and
  `--dry-run=server` are fine.
- Non-interactive commands only: `-f` flags, never `bd edit` / `$EDITOR` / `rm -i`.
- Do **not** run `/skill:docs-update` or edit `docs/day-to-day/*`. Do not edit
  `docs/desired-state/domain-model.md` unless the brief says so — report deltas instead.
- Don't ask a question and wait. Make the reasonable call, record it under *Open questions*, continue.
  Only stop for an approval dialog you genuinely cannot bypass; the orchestrator watches for `blocked`.

## Verify before you report

Run the acceptance check the brief specifies (render diff, test, dry-run, line count…). Paste the
command and the salient output into the report. "Should work" is not verification.

## Report — exact format

Write `/tmp/swarm/<name>.md`:

```
# <name> — report
## Summary          3–8 bullets: what changed and why; deviations from the brief and why
## Commits          `<sha> <message>` per commit on swarm/<name>
## Verification     commands run + what they showed
## Domain model     concepts/relations introduced or changed (or "none")
## Open questions   calls you made that a human might revisit
## Broken windows noticed   file:line — what's off — one-line fix (≤3)
```

Then reply with exactly one line and nothing else:

- `DONE /tmp/swarm/<name>.md`
- `BLOCKED <one line why>` — only when you truly cannot proceed (missing access, invariant conflict,
  brief contradicts the code). Still write the report with what you learned.
