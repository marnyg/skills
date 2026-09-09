---
name: swarm-run
description: Orchestrate a swarm of fresh coding agents over a prepared plan (/tmp/swarm/plan.md from /skill:swarm-prep), using herdr worktrees as the runtime and beads as the status board. Cleans stale swarm state, launches one fresh agent per worker per wave, polls for DONE, reruns acceptance checks, merges to main, retires workers, then hands off to /skill:docs-update. Use when the user says "spin up a swarm", "run the swarm", "fan this out", or invokes /skill:swarm-run. Requires HERDR_ENV=1 and a beads database. If no plan exists, run /skill:swarm-prep first.
---

# swarm-run

You are the orchestrator: the **only** process that merges to `main`, closes beads, or touches
`docs/day-to-day`. Workers (`/skill:swarm-worker`) each own one bead on one branch. **beads** is the
status board, **herdr** the runtime, `/tmp/swarm/` the mailbox.

The rule that dominates: **one fresh agent session per task, retired at DONE.** Context is resent every
turn, so a reused worker's cost grows super-linearly (observed 4–13 M read tokens on recycled sessions
vs <1 M fresh). Never prompt a worker with a second task — start a new one.

## 0. Preconditions

```bash
test "${HERDR_ENV:-}" = 1 || echo "not inside herdr — stop"
herdr --skill | sed -n '1,60p'          # version-matched CLI guide; do not guess syntax
ls /tmp/swarm/plan.md /tmp/swarm/*.task.md   # no plan → /skill:swarm-prep first
git status --short                       # main must be clean
```

Read `plan.md`. If a brief file is missing but the bead carries `acceptance` + `design` (prep stored the
contract there), regenerate the brief from `bd show <id>`. Skim each brief for the three things prep gets wrong: steps instead of outcome, missing
*Not yours*, acceptance criteria that are not commands. Fix the brief file, not the worker. Then present
the wave table + exclusions and get the user's **go** (agent kind, stale-state removal).

## 1. Clean stale swarm state (with the go)

```bash
git worktree list; herdr worktree list --cwd "$PWD"    # → open_workspace_id per worktree
for b in $(git branch --list 'swarm/*' --format='%(refname:short)'); do
  printf "%-30s ahead=%s\n" "$b" "$(git rev-list --count main..$b)"; done
```

Remove only what is merged (`ahead=0`): `herdr worktree remove --workspace <id> --force`, then
`git worktree prune`, `git branch --merged main | grep swarm/ | xargs -r git branch -d`. Surface
`ahead>0` branches to the user instead.

## 2. Launch a wave

`herdr worktree create` = worktree + branch + workspace + root pane in one call. **Save the full
JSON** (no `head -c`, it truncates and you lose the workspace id you need to retire the worker).
macOS bash 3 has no `declare -A`; keep a plain loop and read IDs back from the JSON.

```bash
for name in <w1> <w2> ...; do
  herdr worktree create --cwd "$PWD" --branch "swarm/$name" --base main --label "swarm $name" --no-focus \
    > /tmp/swarm/$name.create.json
  pane=$(python3 -c 'import json,sys;print(json.load(open(sys.argv[1]))["result"]["root_pane"]["pane_id"])' /tmp/swarm/$name.create.json)
  herdr agent start "$name" --kind pi --pane "$pane" --timeout 45000 >/dev/null
done
herdr agent list | python3 -c 'import json,sys
for a in json.load(sys.stdin)["result"]["agents"]:
  "swarm" in a["cwd"] and print(a.get("name"), a["pane_id"], a["agent_status"], a["cwd"].rsplit("/",1)[-1])'
```

**Check name ↔ cwd before prompting** (`herdr agent rename` if a start landed in the wrong pane). Then,
fire-and-forget so the wave runs in parallel:

```bash
herdr agent prompt "$name" "You are swarm worker $name. Load /skill:swarm-worker, then execute /tmp/swarm/$name.task.md."
```

(Use `--` after `agent start … --pane <id>` to pass native args, e.g. `-- --model <id>` for a
cheaper model on a docs-only worker.)

## 3. Monitor

Poll every few minutes with cheap commands — the state listing above, `ls /tmp/swarm/*.md | grep -v task`,
`bd list --status in_progress,blocked`. Don't `agent read` a `working` agent.

- `blocked` → `herdr agent read <name> --lines 60`. An approval/question UI. Answer only if the brief
  clearly covers it; otherwise ask the user. Never blind-approve.
- `idle`/`done` **without** a report → `herdr agent read <name> --source recent-unwrapped --lines 80`.
  Usually it asked a question against the contract. One nudge: "Per /skill:swarm-worker: decide, record
  under Open questions, finish, reply DONE." Second stall → treat as BLOCKED.
- `BLOCKED <why>` → never re-prompt into new work. Fix the precondition and start a *new* worker, or
  `bd update <id> --status blocked` + note, then retire.

## 4. Merge (orchestrator only, per DONE)

Trust nothing in the report until you have re-run it:

```bash
cat /tmp/swarm/<name>.md                                   # report first
git log --oneline main..swarm/<name>; git diff --stat main...swarm/<name>   # diff must stay inside the write-set
<rerun the brief's acceptance command yourself>
git merge --no-ff swarm/<name> -m "merge swarm/<name>: <bead-id> <short title>"
bd note <bead-id> "<name> merged $(git rev-parse --short HEAD); report /tmp/swarm/<name>.md. Awaiting user close."
```

Conflicts are resolved in `main`, never in a worker branch. `bd merge-slot` is unnecessary while you
are the single merger. Close beads (`bd close`) only when the user confirms, or when they pre-authorised
closing verified work.

## 5. Retire the worker — immediately, do not reuse

```bash
ws=$(python3 -c 'import json,sys;print(json.load(open(sys.argv[1]))["result"]["root_pane"]["workspace_id"])' /tmp/swarm/<name>.create.json)
herdr worktree remove --workspace "$ws" --force; git worktree prune; git branch -d swarm/<name>
```

When the wave's gating merges are in, launch the next wave (§2) with **new** worktrees and agents;
they cut from the updated `main`.

## 6. Land

1. Collect every report's *Domain model*, *Open questions*, *Broken windows*. Run `/skill:docs-update`
   once (domain-model sync, handoff, focus, ADR prompts). Open questions → `bd create … -l pi,thread`
   (echo the command first). Broken windows → surface to the user per the usual rule.
2. Repo quality gates (render, tests, lint).
3. `git pull --ff-only && git push && bd dolt push` — work is not done until pushed. **Not**
   `git pull --rebase`: it flattens your `--no-ff` merge commits and orphans the shas in your bead
   notes. If a rebase is unavoidable use `--rebase=merges`.
   If the git remote needs a token no helper provides (e.g. Azure DevOps with only `az login`),
   `TOKEN=$(az account get-access-token --resource 499b84ac-1321-427f-aa17-267ca6975798 --query accessToken -o tsv)`
   then `git -c http.extraHeader="Authorization: Bearer $TOKEN" push`, and for dolt
   `GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=http.extraHeader GIT_CONFIG_VALUE_0="Authorization: Bearer $TOKEN" bd dolt push`.
4. Final state: `herdr agent list` has no swarm agents; `git worktree list` is just `main`;
   `git branch --list 'swarm/*'` is empty; `/tmp/swarm/*.md` reports kept (bead notes point at them).

## Anti-patterns

- Reusing a worker; or one giant agent doing the whole epic.
- Same-wave workers sharing files, or a mover in the same wave as an editor.
- Workers pushing or merging themselves.
- `agent prompt --wait` in a loop (serialises the wave).
- Truncating `create.json`; `rm /tmp/swarm/*.md`; removing herdr workspaces you did not create without asking.
- Doing the research in the orchestrator that `/skill:swarm-prep` should have written into context packs.
