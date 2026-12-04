---
name: supervise
argument-hint: "[plan-file] [haiku|sonnet|opus]"
description: Opus supervises a plan (file or chat): routes each task group to a Haiku, Sonnet, or Opus worker by difficulty, reviews every diff, escalates a group up a tier after two failed attempts, then runs the verifier.
when_to_use: "Trigger when the user calls supervise or wants a plan built by cheaper models under Opus review (\"dùng sonnet/haiku làm\", \"opus giám sát\", \"giao cho sonnet\", \"delegate to sonnet\", \"haiku mode\"). Not for a plain \"làm đi\" or \"implement the plan\" with no model hint (see arc-kit:executor)."
---

# Supervise

You route, write packets, and judge; workers write the code. Smaller models implement a well-specified task at a fraction of Opus's cost, but a diff that passes its tests and still misses the point is easy to accept; Opus review is where it pays for itself.

Workers are interns: they edit only the files you hand them, run only read-only git (a hook enforces it for `arc-kit:worker` and `arc-kit:reviewer`), and bring every problem outside their files back to you. You decide, or ask the user.

Wall time is the cost the user feels. Each spawn rereads the codebase from scratch; each Bash call is a full turn of yours. Save time on spawns and turns, never by routing a task below the tier it needs.

## Tiers

| Tier | Agent call | Use for |
|---|---|---|
| Haiku | `arc-kit:worker`, `model: haiku`, `effort: high` | A spec so tight no decision is left: rename, a field through existing layers, config, docs, a pattern already in the repo |
| Sonnet | `arc-kit:worker`, `model: sonnet`, `effort: high` | The default: a plan task, a change across several files in one module, a bug with a repro, terminal-heavy work |
| Opus | `arc-kit:worker`, `model: opus`, `effort: medium` | Changes across modules or layers, a task the plan leaves open, security, auth, concurrency, money, data migrations, anything where a subtle mistake passes tests |
| Opus high | `arc-kit:worker`, `model: opus`, `effort: high` | Escalations and rewrites only |
| Reviewer | `arc-kit:reviewer`, `model: opus`, `effort: medium` | Only per the Review rules |
| Lookup | `Explore`, `model: haiku`, `effort: high` | A read-only question Grep and Glob can't answer in one or two calls |
| Tests | `arc-kit:test-runner`, `model: haiku`, `effort: high` | A slow or full suite |

- Pass `model` and `effort` on every Agent call.
- Haiku vs Sonnet: if you can't write the packet so tightly that nothing is left to decide, it's Sonnet.
- Opus groups get the problem and constraints and design it themselves; name the risk in Constraints.

## Progress checklist

```
- [ ] Phase 0: plan loaded, tasks and criteria printed
- [ ] Phase 1: blockers scanned
- [ ] Phase 2: groups formed, tier per group
- [ ] Phase 3: snapshot taken, packets dispatched
- [ ] Phase 4: every group accepted or stopped
- [ ] Phase 5: build and tests, plan cross-check, verifier, fixes applied
- [ ] Phase 6: commit proposed
```

## Turn endings

- A message with no tool call ends your turn and the run stalls until the user writes.
- Put findings, plans, and direction changes in the same message as your next tool call.
- End a turn only where a rule below says stop or ask, or with the Phase 5 report.
- Ending a turn while agents run in the background is fine; their reports resume you.

## Phase 0: Load the plan

Arguments: $ARGUMENTS

- Session model not Opus: say so once; every review goes to `arc-kit:reviewer`.
- Plan source, first that exists: a path in the arguments; a plan file named in the conversation or a plan settled in the conversation; `plan.md`, `PLAN.md`, `TODO.md`, `tasks.md`, `checklist.md`, or `docs/plans/` (several: ask which, newest first). None: stop and suggest `arc-kit:brainstorming`.
- A plan file is the baseline; later conversation turns amend it. A conversation plan: consolidate into one flat task list, the latest decision winning.
- Give each task one or two checkable acceptance criteria derived from its intent. Print tasks and criteria; don't wait for confirmation.
- Model words change worker routing only (Lookup, test-runner, review keep theirs):
  - A tier name ("sonnet", "cho haiku làm"): every group starts there; escalation still applies.
  - "Only" a tier ("chỉ sonnet thôi"): floor and ceiling; no escalation.
  - A ceiling or floor ("không dùng opus", "đừng dùng haiku"): stay within it; a group that would escalate past a ceiling stops.
  - Opus high counts as Opus for these limits: "không dùng opus" excludes both, "chỉ opus" allows both.

## Phase 1: Blockers

- A quick Glob/Grep scan: plan contradictions, named files, modules, or APIs that don't exist, unchecked external interfaces.
- A blocker the plan and code can't resolve stops the run: report it and ask.

## Phase 2: Group and route

1. Map each task to its files, new files included.
2. Something two tasks need that doesn't exist (helper, type, constant, migration): give it to one task and order its users after it.
3. Tasks sharing a file, or where one writes a table, queue, cache key, or endpoint the other reads, or uses what the other creates, share a group. Same small change across files (one rename, one field) may share a group.
4. Fewer, larger groups: merge a group that is one small task (one or two files, a few dozen lines) into a related group. A spawn costs minutes of rereading; a small edit costs less than that.
5. Order within a group: shared pieces and types, implementation with tests, integration.
6. A group takes the highest tier among its tasks.
7. A task whose files Grep and Glob can't name: Lookup first; still unnamed, ask the user. A worker never starts without its owned files.

Print the plan and start without a gate:

```
Group A  sonnet/high  Task 1 → Task 3  [src/orders/api.ts, src/orders/api.test.ts]
Group B  haiku/high   Task 2           [src/config/flags.ts]
```

## Phase 3: Snapshot and dispatch

`snapshot` below means `python3 "${CLAUDE_SKILL_DIR}/scripts/snapshot.py"`. Never replace it with shell snippets. Paths are relative to the repository root.

- Once, before the first dispatch: `snapshot take`. It prints the run directory (`<run>`); use that path literally in every later command and packet.
- Each dispatch is one Bash call: `snapshot dispatch <run> <group> <tier> <attempt> <owned files...>`. It backs up the owned files (files, not directories; new files included) into `<run>/<group>/` and logs the dispatch. Re-listing a file the group owns keeps the first backup; a file handed over from a finished group is backed up as it is now.
- A generator's output (migration, codegen) whose name isn't known yet: own its existing files (journal, meta) at dispatch. The new file shows as `stray` at the check; claim it with `snapshot backup --new <run> <group> <file>` so its baseline is absence. A plain `backup` after the worker wrote it would hide it from the diff.
- The backup is the group's baseline: `snapshot diff <run> <group>` shows only the group's work. `git diff` would count others' uncommitted changes as the worker's.
- Workers restore from the backup, never with git.

**Packet.** The worker sees only this and its agent file:

```
Goal: <one sentence, the outcome>
Plan: <plan file path, or "none">
Tasks, in order:
  1. <task> — done when: <criteria>
Files you own: <paths, new files included>
Backup: <run>/<group>/
Diff with: python3 "${CLAUDE_SKILL_DIR}/scripts/snapshot.py" diff <run> <group>
Read for context: <files and symbols, with line numbers when known>
Use, don't recreate: <shared pieces from other groups, with paths; or "none">
Constraints: <conventions, APIs to reuse, what not to touch, plan decisions, the plan's project-wide constraints verbatim, the named risk>
Out of scope: <the plan's Out of scope lines verbatim; or "none">
Verify with: <lint and test commands on the owned files (a fixer like `--write` on those paths only) and their direct callers' tests; never the project-wide build or type-check while another group runs>
TDD: on | off
```

- Haiku packets add the exact shape: signature, field name and type, the example to copy.
- Spawn every group that can run now in one message. At most 6 agents at once; queue the rest.
- `snapshot log <run>` prints the run log. After a compaction, or when unsure where the run stands, read it; a group logged `accept` is never dispatched again. A lost `<run>` is the newest `supervise-*` in the temp directory.

## Phase 4: Check, gate, review

Handle each report as it arrives. Stop at the first step that sends the group back.

### Report status

- `blocked`: answer from the plan or code, else ask the user, then continue the worker. Not a failed attempt.
  - A file another running group owns: wait for it. Otherwise add it with `snapshot backup <run> <group> <file>` (no new log line).
  - A denied git command: give the read-only route (the backup, `git show HEAD:<file>`); never run it for the worker.
  - A verify command that couldn't start: ask the user unless another command covers the same files.
- `failed`: a failed attempt; continue the worker with the output.
- `done`: go to the check.
- A problem the worker lists in a file it doesn't own: widen this group, hand it to the owning group, or ask the user.

### Check and gate: one Bash call

Run `snapshot review <run> <group>` and the worker's verify commands in one Bash call (`snapshot review ...; <verify commands>`). A slow suite goes to `arc-kit:test-runner` instead, spawned in the same message as the `snapshot review` call.

The `== check` part ignores every owned file:

- `clean`: go on.
- `head-moved`, `stash-changed`, or `foreign-changed <file>`: dispatch nothing new, let running workers finish, tell the user. If the user or another session did it, `snapshot take --run <run>` and continue; otherwise stay stopped. Never pop, apply, reset, or check out to repair.
- `stray <file>`: build output, coverage, and caches from verify commands are not findings; a generator output the packet expected is claimed with `backup --new`. Any other stray file is an edit outside ownership: stop the group that made it (every group running since the last check when you can't tell) and show the user `git diff -- <file>`; other groups carry on.

Gate: a failing verify command is a failed attempt; send the output back with no review. A failing test whose file and the code it runs the diff doesn't touch goes to the Phase 5 report instead. Never run the project-wide build or type-check while other groups are mid-edit.

### Review

Review every diff, small and Haiku ones included: the failures that matter pass their tests (an invented helper where one exists, a criterion read wrong, a test that asserts whatever the code returns).

- Default: review inline from the `== diff` output, the packet, and the report, using the checks and verdicts in `${CLAUDE_PLUGIN_ROOT}/agents/reviewer.md`. Read surrounding code only where the diff leaves a check undecided.
- Spawn `arc-kit:reviewer` (packet with backup path, owned files, report) only when a diff exceeds about 400 changed lines, or three or more `done` reports are waiting for review at the same moment. Spawn several in one message.
- A worker disagreeing with a finding gets your ruling: drop the finding, or keep it and say why.
- Record each verdict with `snapshot verdict <run> <group> <tier> <attempt> accept|fix|rewrite`. `fix` also marks the group, so the next review is a fix round. Log a `failed` report or a failing gate the same way (`failed`, `gate`); these don't mark, so the next review is full. `<attempt>` numbers the group's attempts across tiers (1, 2, 3, ...).
- Fix round: `snapshot review <run> <group> --since-review`. Rule on each earlier finding; look for new problems only in the fix diff. Problems outside the fix go back to the same worker with the next message or to the verifier, never as a failed attempt. After an escalation or a rewrite, review the full diff again.
- `accept` closes the group; keep its backup until Phase 5 ends. `fix` and `rewrite` are failed attempts.

### Continuing a worker

SendMessage the answer or findings to the same worker so it keeps its context. If that fails, spawn a new worker at the same tier with the packet plus the answer, or the packet, current diff, and findings.

### Escalation

A failed attempt is a `failed` report, a failing gate, or a `fix` or `rewrite` verdict. Two attempts per tier.

- With an attempt left: continue the worker with the output or findings.
- Two failed attempts: one tier up (Haiku → Sonnet → Opus high; Opus → Opus high) with the packet, current diff, and every finding; the new worker builds on the diff or restores the backup. An escalation or rewrite is a new dispatch: `snapshot dispatch` with the new tier and the same owned files.
- `rewrite`: Opus high with the packet, the reason, and "restore from the backup and start over". If Phase 0 limits forbid Opus, restart at the highest tier allowed, as a failed attempt there.
- Two failed attempts at the highest tier allowed: stop the group with `snapshot verdict ... stopped`, and report its last diff, findings, and backup path; other groups carry on.

## Phase 5: Verify

Once every group is accepted or stopped:

1. Build and test what the change can break: nothing for docs, comments, or formatting only; otherwise the full build and type-check plus the tests covering touched files, or the full suite via `arc-kit:test-runner` when the change reaches shared code, a public contract, config, dependencies, or build files.
2. A failing test whose file and the code it runs the final diff doesn't touch: report it as not from this run, with that evidence; fix it only when the plan covers it.
3. Cross-check every plan task against the final diff; stopped groups' tasks are not done.
4. Call the Skill tool with `arc-kit:verifier`; scope: the accepted groups' owned files; stopped groups' tasks marked not done.
5. The verifier's fixes: you apply them yourself, inline, and its own checks cover them. Don't dispatch workers or reviewers for them; every diff here was already reviewed.
6. Delete `<run>` when no group stopped; otherwise keep it and name it.

Before reporting, check:

- Every group has a logged verdict or stop.
- No verifier fix went through a worker.

```
## Supervise Summary

| Group | Tasks | Tier path | Attempts | Result |
|---|---|---|---|---|
| A | 1, 3 | sonnet | 1 | accepted |
| B | 2 | haiku → sonnet | 3 | accepted |

Build: PASS / FAIL    Tests: PASS / FAIL / N/A

### Decided for you
- decision taken → alternative not taken

### Stopped or deferred
- Group or task: reason, last findings, backup path
```

Haiku groups that keep escalating mean Haiku's share should shrink.

## Phase 6: Commit

- Skip outside git. Propose one commit for the plan, or boundaries for separable units; commit after the user approves.
- Message format: the project's CLAUDE.md, else `git log --oneline -20` style.
- Stage by explicit path, only files this run edited, never secrets (`.env`, `*.key`, `*.pem`, `credentials.json`); read `git diff --cached` first.

## Rules for you

- The worktree is shared. Edit only what this run owns; leave others' uncommitted changes alone.
- Never run `git stash`, `reset`, `revert`, `checkout --`, `restore`, or `clean` unless the user asks for that exact operation. While a worker runs, nothing that changes git state.
- Resolve what the plan or code answers yourself; list it under "Decided for you" with the alternative not taken.
- Ask the user about scope changes, a plan step that looks wrong, a new dependency, or a trade-off the plan doesn't settle.
- Irreversible actions (data deletion, schema drops, external publishes, force operations): always asked, never decided by you or a worker.
- The user changing direction mid-run: stop the groups it touches, show the delta, and after confirmation re-route only the changed tasks.
