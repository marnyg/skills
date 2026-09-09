---
name: swarm-prep
description: Groom beads work into a swarm plan — select swarmable leaves, split into file-disjoint waves, do the research ONCE, and write per-worker briefs plus context packs under /tmp/swarm/ so workers never re-explore the repo. Use before /skill:swarm-run, when the user says "prepare a swarm", "groom the ready tasks", "what can we fan out", or invokes /skill:swarm-prep. Can run in a separate, cheaper-model session; the output is files, not conversation.
---

# swarm-prep

Turns `bd ready` into `/tmp/swarm/plan.md` + one brief (and context pack) per worker. This is the
phase where tokens are saved: every `bd show`, `rg`, and file skim done here is done **once**,
instead of once per worker. Prefer running it as its own session (see *Running cheaply*) so the
research does not sit in the orchestrator's context for the rest of the day.

Output contract (what `swarm-run` consumes):

```
/tmp/swarm/plan.md               waves, worker↔bead table, exclusions, open questions for the user
/tmp/swarm/<name>.task.md        the brief (what to deliver, how it is accepted)
/tmp/swarm/<name>.context.md     optional pre-extracted context (bd show output, file excerpts)
```

`<name>` is short, lowercase, `[a-z0-9-]`, ideally `<lane>-<topic>` (e.g. `f-tenant-base`). It becomes
the branch `swarm/<name>`, the herdr agent name, and the `--actor`.

## 1. Inventory

```bash
bd ready -n 40
bd list --status in_progress,blocked
bd swarm validate <epic>; bd swarm status <epic>     # if work hangs off an epic: waves from the DAG
```

Drop `[epic]` rows — they are containers. For every remaining leaf: `bd show <id>`.

## 2. Classify

| swarmable | not now — record in plan.md "Excluded" with the reason |
|---|---|
| self-contained code/docs change | needs cloud resource creation, spend, secrets, or a human on the other end |
| locally verifiable (render diff, test, dry-run, line count) | verification needs a grant that hasn't landed |
| all deps closed | `blocked`, or depends on open beads |
| bounded (one session, <~2h of agent work) | vague or a spike whose output is a conversation |

Spikes *can* be swarmed if the deliverable is a written memo with a recommendation. A bead whose
description contains "figure out whether…" is a design question, not a worker task: ask the user now or
make it a `spike` (or run `/skill:grill-design` if the design itself is unsettled).

**Fix lies in the graph before waving.** If B practically needs A's output but `bd ready` shows both,
`bd dep add <B> --blocked-by <A>` (echo it first). Parallel dispatch off an untruthful ready-queue is how
workers collide. Do not add fake edges "to be safe" — that serialises work that could run in parallel.

## 3. Wave

For each swarmable bead list the files it will **create/modify/move** (best guess; `rg` the obvious
paths). Two beads in one wave must be file-disjoint. A bead that *moves* files forces every bead that
edits those files into the next wave. Docs-sync work (`domain-model`, `goals`, `focus`, `handoff`) is
never a worker task — `swarm-run` does it once at the end via `/skill:docs-update`.

Sanity: 3–6 workers per wave. More than that and the orchestrator's merge/review step becomes the
bottleneck; fewer and the setup overhead dominates.

## 4. Research once, write it down

First persist the handoff contract **on the bead**, in beads' native fields, so it survives `/tmp` and
sessions and `swarm-run` can regenerate a brief from `bd show` alone:

```bash
bd update <id> \
  --acceptance "<mechanically checkable: the command(s) and expected result>" \
  --design "Read first: <paths/bead ids>. Write-set: <paths/globs this bead may create/modify>. Must not touch: <paths>."
```

Write-set is mandatory and concrete (paths, not "the backend"); it is the input to wave validation.
Then expand into the files below.

For each worker, gather what a competent engineer would look up before starting, and put it in the
files below. Aim: the worker's first tool call is an edit or a targeted read, not `ls`/`bd ready`.

**`<name>.context.md`** (cap ~150 lines; it is resent every worker turn):
- `bd show <id>` for the task, trimmed to description/notes/acceptance (drop the header noise).
- Trimmed `bd show` of directly referenced beads/decisions (the *notes* usually carry the design).
- File excerpts with `path:line-range` headers for: the header comment of each file to be edited,
  the exact block to change, the pattern to imitate (e.g. one existing ADR's section headings).
- Existing conventions the worker must match (naming, label sets, doc voice) — one line each.
- Verified facts about the environment: which CLIs exist (`which kubectl promtool nix`), whether the
  cluster is reachable, where the kubeconfig is.

**`<name>.task.md`** (the brief; ~40–70 lines):
```
Your name: <name>. Branch: swarm/<name>. Bead: <id>. Follow /skill:swarm-worker.
Context pack: /tmp/swarm/<name>.context.md (read it; don't redo that research).

Task: <one paragraph — the outcome, not the steps>

Read (only if not covered by the context pack): <explicit paths with line hints; bead ids>

Deliver:
1. <artifact> — <constraints>
2. ...
N. Acceptance: <the exact command(s) and expected result; the orchestrator will rerun this>

Not yours (a wave-mate owns these; do not edit): <paths>
Out of scope: <what a diligent agent would be tempted to do but must not>
Report: domain-model deltas, open questions, broken windows — per /skill:swarm-worker.
```

**Mark what you did not verify.** A brief stating a fact the worker will build on ("the key takes a
Go duration", "this caches the resource list") must either cite where you checked it or say `verify:`.
Workers trust briefs; a confident wrong claim costs a rework cycle or, worse, ships. (Observed: two
such claims in one brief, both wrong, both caught only because the worker read upstream source.)

Good acceptance criteria are mechanical: "`kubectl kustomize config/overlays/tst` before/after diff is
empty", "`promtool test rules` passes", "ADR ≤150 lines and ADR-0005 diff is exactly 2 hunks".

## 5. plan.md

```
# Swarm plan — <date>
## Wave 1
| worker | bead | scope (one line) | files owned |
## Wave 2 (after: <which wave-1 merges>)
...
## Excluded
| bead | why | who unblocks |
## Orchestrator-only
- 21q.7-style docs sync via /skill:docs-update after the last merge
## Questions for the user
- agent kind (default pi), OK to remove stale swarm worktrees, anything in Excluded to force in?
```

Hand back: "Plan at /tmp/swarm/plan.md, N briefs ready. Run /skill:swarm-run." Do not launch anything.

## Running cheaply

Research + extraction is mostly reading and copying; it does not need the strongest model. Options:

- Same herdr session, separate pane, cheaper model, ephemeral:
  `pi --model claude-haiku-4-5 --no-session -p "Load /skill:swarm-prep and prepare a swarm for the ready beads in $PWD."`
  (or `herdr agent start prep --kind pi --pane <id> -- --model claude-haiku-4-5` and prompt it).
- The orchestrator reviews `plan.md` and skims each brief before `/skill:swarm-run`. The judgement
  calls — what is excluded, wave boundaries, acceptance criteria — are cheap to *check* and expensive
  to *derive*, so a review pass by the stronger model is the right split.

Things a cheap prep model gets wrong most often: it lists steps instead of an outcome; it forgets
*Not yours*; it writes acceptance criteria that are not commands. Check those three.

## Hygiene

- `mkdir -p /tmp/swarm/archive && mv -f /tmp/swarm/*.md /tmp/swarm/archive/` before writing. Never
  `rm` old reports — bead notes reference them by path.
- Do not create or modify beads except `bd note <id> "swarm-prep: brief at /tmp/swarm/<name>.task.md"`.
  Missing sub-tasks you discover go in plan.md *Questions*, not into `bd create`.
