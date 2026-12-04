# Changelog

All notable changes to `arc-kit` are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [1.20.0] - 2026-12-04

### Changed

- `supervise`: faster runs with the same routing; on two real runs the time went to reviewer spawns on the critical path, snapshot bookkeeping turns, and a verifier fix loop through workers.
  - Review is inline by default; `arc-kit:reviewer` is spawned only past about 400 changed lines or with three or more diffs waiting.
  - Small one-task groups merge into related groups instead of getting their own worker.
  - Phase 5 calls `verifier supervised`: completeness only, no second review of diffs already reviewed per group, no own plan cross-check. The supervisor closes the gaps itself instead of dispatching workers.
  - A pre-report checklist covers verdicts logged and verifier fixes.
  - The skill is rewritten terse (20 KB to 16 KB).
- `verifier`: one review agent instead of four, launched as `general-purpose`, never `arc-kit:reviewer`, so a run costs one spawn on the critical path (skill and checklists 45 KB to 15 KB).
  - One `general-purpose` reviewer reads `review.md` (correctness, contract, tests, dead code, UI and React correctness when touched) plus the security checklist. A separate Security agent runs only when the diff touches auth, payments, secrets, webhooks, or a data-deleting migration, or exceeds about 400 changed lines.
  - Shape keeps only dead code, reimplementation, and leftovers; the rewrite-from-contract `simplify` pass, its ranks, the optimize items, and the comments and docs items are gone (`comment-lint` and `test-guard` cover comments and junk tests).
  - The Verify agent runs only for high security findings; the session checks every other finding's evidence itself and lists the ones it rejects under Disputed.
  - Reviewers no longer call `ui-check`, `state-check`, or `api-contract`, run guards in a temp directory, or audit dependency versions; the summary suggests the domain skills instead.
  - Phase 0 is read-only until the gaps are answered; the reviewer runs even on a one-line diff, never inline. Checks only read (no `lint:fix`, `--write`, or install); the formatter runs on the session's own edits only.
  - "Cứ làm, đừng hỏi" asks nothing: extras are kept, ask-first fixes skipped and listed.
  - `supervised` argument: Phase 0, then checks only if Phase 0 edited code; no review agents.
  - A pre-summary checklist; the summary folds skipped, unconfirmed, and disputed findings into one section.
  - `review-shape.md`, `review-logic.md`, `review-ui.md`, and `react-performance.md` are replaced by `review.md`.
- `executor`: Phase 4 drops its own plan cross-check; `verifier`'s Phase 0 does it.
- `snapshot.py`: `backup --new` claims a generator's output (a migration) with absence as its baseline. `dispatch` (backup and log), `review` (check and diff, run in the same Bash call as the verify commands), and `verdict` (log, and mark on `fix`) replace three to four calls per event with one.
- `task-brief`: three restated sentences cut to fit the 20 KB skill budget (20063 to 19907 bytes); no behavior change.
- `brainstorming`: design and plan go in one message with one approval, sectioned like the saved doc. Discovery reads inline and hands off to Explore only past several modules or ~15 files. The fresh-reader subagent is gone; the reply recommends `plan-auditor`. The design message shows the doc block exactly as saved, chat notes outside it; one Plan line per file; unchanged code appears only as a constraint an implementer would otherwise break; YAGNI names only features it deleted; a pre-send checklist removes stays-unchanged lines, greppable assumptions, check-less or split Plan lines, and rationale; "just do it" puts defaults in Decisions under the same single approval. The skill is rewritten terse; `examples/skip-design.md` and `examples/user-pivots.md` are folded into its Dialogue rules.

## [1.19.0] - 2026-11-12

### Changed

- `verifier`: the five reviewers become one per kind of reasoning.
  - Shape (`review-shape.md`, absorbing quality, reuse, efficiency, and comments and docs) states each touched unit's contract from its callers, tests, and task, deletes what serves no entry, and rewrites the unit from the contract alone, reporting a smaller version as `simplify` with concept counts before and after. Findings carry a `rank` (`delete`, `simplify`, `optimize`); the highest that works wins, and a shared helper counts only when total code shrinks. Unsearchable names are `shape` findings without a rank; placeholders are `correctness` findings.
  - Logic (`review-logic.md`) covers edge cases, error paths, concurrency, migrations, contract breaks, and tests. Security (`review-security.md`) runs alone. UI runs only on UI diffs. Small diffs fold Security, and UI when it would run, into Logic unless they touch auth, payments, secrets, or a data-deleting migration.
  - Each reviewer reports one defect per finding, only in its own categories. `line` may be a range; the evidence check finds the quote near it instead of at an exact line.
  - A fresh Verify agent (`review-verify.md`) tries to refute every high or medium correctness, contract, tests, and security finding without the finder's reasoning; rejected findings are listed with what stops them.
  - Every `simplify` rewrite is asked before it is applied, gets a characterization test when nothing covers the unit, and is undone if its tests fail.
  - "Harmless redundancy" no longer shields a function, parameter, type, state, or layer nothing needs.
- `arc`: write the minimum, then check it: after writing a unit, point each function, parameter, branch, type, and piece of state at a need of its callers or the request, delete the rest, and rewrite to a version with fewer of them when one covers the same needs.

## [1.18.0] - 2026-11-01

### Added

- `security-audit`: source-only security audit of a repository, some paths, or a diff. Reconnaissance seeds a coverage ledger, hunters work ledger units with the attack-class and companion references, coverage critics find gaps, a fresh verifier tries to refute every candidate, and records are verified again before `REPORT.md`, `FINDINGS-DETAIL.md`, and `NEEDS-VALIDATION.md` are written. Nothing in the target is built, tested, or run: `confirmed` needs a complete source trace with every control shown not to stop it and carries a reproduction for the owner; a fact only running code or a deployment can settle is `needs_validation` with a `test` or `deployment` plan. Git history and dependency advisories go through parent lookups. Profiles `quick` (default), `standard`, `deep`, an optional agent budget, and additive prior runs. `findings.json` and `coverage-ledger.json` are checked by bundled Node validators. User-invoked only (`/arc-kit:security-audit`).
- `security-reader` agent: the only agent `security-audit` delegates to; it has Read, Grep, and Glob and nothing else, so it can't run commands, edit files, or reach the network.

## [1.17.2] - 2026-10-27

### Changed

- `task-brief`: the brief hands over the best way to do the task the evidence supports, not only what must not break. Every choice goes through four steps: the evidence picks (an option at least as good on every axis, or the others break a MUST or keep a defect) and it becomes a fix; only running code can tell, so the better option is taken with a Check; cheap to undo, so the brief takes the better option and says how to switch back; only what is left is a Decision (a trade-off people weigh differently, hard to undo, or a fact only the user knows). Decisions carry a recommendation instead of a default, never today's behavior just because it is the smaller change, and each option, keeping today's behavior included, states its effect in full sentences (what changes, for which input, who notices) instead of a "what a wrong pick breaks" field. Results the user or another agent supplied are evidence. A keep names what keeping costs. Done when carries the measured gain of each fix. A speed-up that keeps work inside a limit ranks with wrong results. Points are referred to by name, not number. A self-check before replying settles any Decision the writer would bet on. Constraints list only what a consumer, test, or spec depends on, naming who; other behavior kept is a keep with its cost.

## [1.17.1] - 2026-10-27

### Changed

- `task-brief`: the reply is one `markdown` fenced block holding the whole brief, nothing rendered outside it, with no nested code block or blockquote inside (commands and quotes stay inline). A request that asks for a file ("save", "ghi file", a path) writes `docs/brief-YYYY-MM-DD-<slug>.md` without asking, and the reply is only the path, `Not read:`, and `Report:`. The scan skips earlier `docs/brief-*` files unless the user names one.

## [1.17.0] - 2026-10-27

### Added

- `task-brief`: stack-neutral copy of `mgi-kit:work-brief`. Scans the code one task touches, read-only, and writes a brief an orchestrator or another agent plans from (task, scope, current state, points to watch tagged confirmed or suspected with `path:line`, constraints, decisions with defaults, checks, done conditions, Report line). Names `arc-kit:refactor`, `arc-kit:debug`, `arc-kit:research`, and `arc-kit:verifier` where the task calls for them. User-invoked only (`/arc-kit:task-brief`).

## [1.16.1] - 2026-10-25

### Changed

- `arc`: lint, format, and type-check run after any code change; tests run only when the change touches logic they cover, once after the edits; the full suite only on request or for shared modules, public contracts, schema, dependencies, or build config.
- `executor`: a task validates once its edits are done, running only tests covering logic it changed; a task that can't alter behavior runs none.
- `comment-lint`: the width limit is fixed at 200 columns.

### Removed

- `comment_lint_width` option.

## [1.16.0] - 2026-10-15

Tuned for Claude Opus 5.5 as the session model and Sonnet 5.5 and Haiku 5.5 as workers.

### Changed

- `executor`, `supervise`, `arc`: a turn ends only on a question only the user can answer, before an irreversible action, or with the final report; mid-run notes ride with the next tool call.
- `arc`: corrections only when they change the user's code, conclusions, or decisions; a mistaken-looking request is flagged in one sentence and done as asked; subagents only for big independent work, never to double-check your own.
- `executor`: sub-agents deliver only their tasks; an unnecessary-looking plan step is done and noted, scope creep is deferred; a direction change deletes dropped tasks from the plan file instead of marking them; the summary omits empty sections.
- `supervise`: every Haiku call (worker and Lookup) at effort `high` (no longer `max`); a packet's verify commands include the tests of the owned files' direct callers; the verifier gets the accepted groups' files in scope and the stopped groups' tasks as not done; a worker blocked on a verify command that couldn't start goes to the user.
- `worker`: never runs the project-wide build, type-check, or full test suite; keeps working until every task is done, then stops without unrequested features, files, docs, or refactors (Suggestions instead); a verify command that didn't start or only checked syntax isn't a pass, packages aren't installed to run it, and the narrowest real check runs when the packet's don't exercise the change.
- `test-runner`: effort `high`; the output log is the one file it writes; reruns capped at 10 failing tests.
- `verifier`: files edited by sub-agents and workers are in scope; `react-performance.md` goes to Agents 3 and 5 on React diffs.
- `brainstorming`: the design doc is self-contained and holds only what gets done (Goal, Decisions, Plan, Assumptions, Verification; no Design or Out of scope section, no rationale, exclusions, or pointers back at the conversation); the fresh-context review becomes a fresh-reader check on Sonnet that explains each Plan line back and lists its questions, missing references, and narrating lines; `examples/happy-path.md` shows a full doc; examples follow the one-choice-per-question rule.
- `plan-auditor`: reads the new doc sections; flags lines that depend on the conversation or narrate what isn't done; rewrites add no rationale or exclusions; sub-agents get every claim in their area.
- `refactor`, `debug`, `research`: concrete approval threshold and no progress stops in refactor; debug records its test baseline; research subagents get the full rules and every criterion.
- `writing`: edit mode drops the re-read; the rebuild rule applies to write mode only.
- `conventions`: layer files are named `conventions-<layer>.md` so Update finds them.
- `handoff`: effort `medium`; the example carries the evidence markers the template requires.
- `fresh-air`: `--model haiku --effort high` instead of a pinned id; no settings re-read step.

## [1.15.0] - 2026-10-15

### Added

- `arc`: a Small tasks section for work that doesn't need the full skill: spec an idea (at most three questions that change the build, user steps, inputs, success criterion, UI states, an acceptance checklist, in chat), build a scoped feature (existing structure and tools, UI states, changed files, dependencies, steps to verify by hand), and diagnose an error (shown apart from inferred, ask for the exact missing log, smallest fix and why it works, repro and verify steps).

### Changed

- `brainstorming`: a question whose every answer leads to the same build isn't asked; a UI feature settles the user's steps, inputs, and each screen's loading, empty, failure, and success states; Verification opens with an acceptance checklist.
- `executor`: the summary lists the files changed, any dependency added and why, and the steps to verify by hand.
- `debug`: the fix is the smallest change that removes the cause; the report adds what is still unconfirmed, why the fix works, and the repro.

## [1.14.0] - 2026-10-14

### Added

- `supervise`: `snapshot log` keeps a run log of every dispatch, verdict, escalation, and stop, read back after a compaction so an accepted group is never dispatched again. `snapshot mark` and `snapshot diff --since-review` make the review after a `fix` a fix round: the `reviewer` rules on each earlier finding and checks only the fix diff, and a problem outside the fix no longer counts as a failed attempt.

### Changed

- Tests run by necessity: a change that can't alter behavior (docs, comments, Markdown, formatting only) runs no build or tests (`arc`, `executor`, `supervise`, `verifier`); otherwise the tests covering the touched files, and the full suite only when the change reaches shared code, a public contract, config, dependencies, or build files, or those tests can't be named. A failing test whose file and the code it runs the diff doesn't touch is reported as not from this change instead of fixed, and doesn't fail a `supervise` worker's gate.
- `executor` and `supervise`: sub-agent prompts and packets carry the plan's project-wide constraints and Out of scope lines verbatim. `supervise` may group tasks making the same small change in different files.
- `plan-auditor`: FAIL for a name the plan introduces that differs between items; FLAG for an input or failure mode a user would hit that no item's check covers, and for an item that decides nothing. `brainstorming`'s Verification section ties each such input to the plan line whose check covers it.
- Tests: an expected value computed by the code under test is a weak test (`executor`, `worker`, `reviewer`, verifier's `review-correctness.md`); a fixed sleep standing in for finished async work is nondeterministic, and `debug` suspects it first in a flaky test. `executor` without TDD sees a bug fix's regression test fail with the fix undone.

Ideas drawn from obra/superpowers (writing-plans, subagent-driven-development, test-driven-development, systematic-debugging), rewritten.

## [1.13.0] - 2026-10-14

### Changed

- `test-runner`: the report stays under 80 lines and 8 KiB; past that, failures with one cause and message are grouped with a count, the rest are listed by name and location, and the report ends with the full log's path.
- Descriptions: `debug` excludes a deployed Azure resource failing live (`mgi-kit:azure-diagnose`); `plan-auditor` excludes code already written (`verifier`); `supervise` states its exclusion as "Not for"; `brainstorming` no longer has a tag-like `<date>-<topic>` path, which marketplace sync rejects; `executor`, `research`, `debug`, `plan-auditor`, and `verifier` are shorter to keep the skill menu in budget.

## [1.12.0] - 2026-10-10

### Changed

- `plan-auditor`: a goal or success criterion that is an activity (`improve`, `investigate`, `clean up`, `make faster`) or names no check that could fail is FLAG, reported above the first item with a rewrite naming the outcome, the proving command or observation, and the threshold.
- `worker`: requested code is written in full, with no placeholder comments, stub bodies, skeletons, or unrequested `TODO`; a task it can't finish is reported `blocked` or `failed`, never `done`. `reviewer` counts a criterion a stub stands in for as not met.

### Removed

- `verifier`: the RTL direction bullet in `review-ui.md`.

Ideas drawn from openai/skills (define-goal) and Leonxlnx/taste-skill (full-output-enforcement, the source of the worker rule), rewritten.

## [1.11.0] - 2026-10-08

### Added

- `test-guard` hook (`PostToolUse` on `Edit|Write`, on by default, `test_guard_enabled` turns it off): when an edit adds test cases to a code file named as a test, it lists each new case and exits 2, asking Claude to delete the junk ones and name the regression each kept test catches. Recognizes Python, JS/TS, Go, C#, Java/Kotlin, Rust, Swift, PHP, and RSpec cases, and reads attribute-style names from the following lines. A case is new only when its name occurs more often than before the edit, so editing, renaming, or moving a case doesn't trigger it; each case is asked about once per session. Tested by `test_guard_test.py`.

### Changed

- Test rules in `arc`, `executor`, `worker`, `reviewer`, and `verifier`: test by necessity, not by imitation. A test needs a nameable plausible regression; the project's existing tests are never the reason; tests of copied constants or strings, markup or style, or only that a call happened are junk; no test is a valid outcome. `executor` with TDD off no longer adds a test for every new behavior, and `verifier` reports junk tests.
- `refactor`: each characterization test pins a call path the refactor touches and names it.
- `supervise`: the Haiku tier takes a test for a named regression instead of a test that follows an existing pattern.
- `comment-lint` reads added lines and skipped paths from the shared `scripts/added_lines.py`.
- `executor` and `worker`: a characterization test pinned before a refactor is an exception to the rule against asserting what the code currently returns.

## [1.10.0] - 2026-10-08

### Added

- `supervise`: Opus loads a plan (file or chat), consolidates it into tasks with derived acceptance criteria, groups them by file overlap with shared helpers and types built first, and routes each group to a Haiku (max), Sonnet (high), or Opus (medium) worker by difficulty. Every diff is measured against a backup of the group's files taken before dispatch and reviewed: up to about 150 lines inline against `reviewer`'s checks, larger ones by `reviewer`. A failed report, a failing gate, or a `fix` or `rewrite` verdict is a failed attempt; two at a tier move the group up one tier, and `rewrite` goes to Opus at high, the ceiling. `haiku`, `sonnet`, or `opus` sets the starting tier, "only" a tier pins it, and a ceiling or floor said in words is honored. A snapshot of HEAD, the stash list, and hashes of uncommitted files outside the run is compared after every report: a moved HEAD, a changed stash list, or a touched foreign file pauses the run for the user, and a stray edit stops its group. Snapshot, backups, the check, and per-group diffs run through `scripts/snapshot.py` (`take`, `backup`, `check`, `diff`), so they behave the same under bash, zsh, and macOS, with paths through symlinks, spaces, non-ASCII names, staged renames, binary files, and files without a final newline; tested by `snapshot_test.py`. Ends with build, full suite, plan cross-check, and `verifier`, and reports each group's tier path.
- `worker` agent (Read, Edit, Write, Grep, Glob, Bash): implements one task packet within its owned files, fixes errors in code its change touched, reports other failures with whether its change caused them, undoes work by hand or from the backup, never with git, and returns a fixed report or stops as blocked.
- `reviewer` agent (Opus, medium, no Edit or Write): returns `accept`, `fix` with `file:line` findings, or `rewrite` for one group's diff against its backup.
- `agent-git-guard` hook (`PreToolUse` on `Bash` and the edit tools, always on): inside `worker` and `reviewer`, allows only read-only git and denies the rest, `stash` included, plus config overrides through flags, `GIT_*` variables, or `HOME`/`XDG_CONFIG_HOME` in front of git, writing or program-launching options, aliases and `git-*` helpers, git started by launchers such as `find -exec`, `xargs`, `watch`, and `env -S`, and any access to `.git/` or git config files; the denial tells the agent to report to the supervisor. Fails closed for those agents and never starts Python for others. Reuses `destructive-guard`'s command walker. Tested by `agent_git_guard_test.py`.

### Changed

- `destructive-guard`: `check_command` and `check_argv` take the per-command check, the whole-command check, and the unparseable-command hint as arguments, so `agent-git-guard` reuses the walk through shells, `eval`, substitutions, wrappers, and obfuscation instead of copying it. An unparseable command's reason now names the keyword it mentions.

### Fixed

- `destructive-guard`: `env -S 'cmd'` and `env --split-string='cmd'` are checked as command lines; before, `strip_wrappers` dropped the value as an option argument, so `env -S 'rm -rf /'` passed.

## [1.9.0] - 2026-10-06

Ideas drawn from jakubkrehel/skills (MIT), rewritten.

### Added

- `verifier`: `references/review-ui.md` for diffs that touch UI files: removed accessibility signals, changes incomplete against their intent, finding status (introduced, regression, pre-existing), and the blast radius of a shared component.

### Fixed

- `collect-diff.sh`: with a dirty tree and no `--base`, commits ahead of upstream are now included; an in-progress rebase, merge, cherry-pick, or revert prints a warning.

## [1.8.1] - 2026-10-06

### Fixed

- `executor`: the sub-agent brief now carries the Decision Framework's "Judgment call resolved without asking" and "Irreversible action" rules, so workers know what goes under "Decided for you" and that asking means stopping and reporting.

## [1.8.0] - 2026-10-05

### Added

- `destructive-guard` hook (`PreToolUse` on `Bash`, off by default, `destructive_guard_enabled`; when off it exits before starting Python): splits compound commands, including `$( )`, backticks, `bash -c`/`-lc`, and wrappers, and treats heredoc bodies as data; denies recursive `rm` or `find -delete` of `/`, `~`, `$HOME`, or `..`, `${IFS}`, and decoded payloads piped into a shell; asks before other recursive deletes, `rsync --delete`, git discards, destructive SQL sent to a SQL client, and docker, compose, kubectl, or terraform teardown; lets build artifacts by relative path and temp paths through. Tested by `destructive_guard_test.py`.
- `scripts/plugin_options.py`: the one reader of `CLAUDE_PLUGIN_OPTION_<KEY>` for `comment-lint` and `destructive-guard`.

### Changed

- `verifier`: each finding quotes `file:line` and the line (the generating code for a framework-generated symbol); an unquoted finding is listed as unconfirmed, never applied. Security or race fixes that change behavior, design decisions, fixes over about 20 lines, removed functionality, user-visible changes, and cross-file helper extractions are asked before applying. Reviewers share a do-not-flag list. Phase 0 runs the plan's behavioral assertions and adds `changed` and `unverifiable`. Correctness covers new enum values and their consumers, conditional side effects, data migrations, flaky and denied-case tests, webhooks, constant-time comparison, CSPRNG tokens, untrusted deserialization, CI injection, and LLM output as input. Checks record the command's own exit code; 127 and uncaptured output are failures.
- `test-runner`: reports the command's exit code, taken before any pipe.
- `plan-auditor`: a FAIL quotes its code line or drops to FLAG; a failure-mode table (handled, tested, visible, logged) replaces the timeout check; medium depth checks revert history on touched paths; 8+ files or 2+ new modules must answer whether fewer moving parts would do.
- `brainstorming`: checks the premise; lists siblings of a touched family member and overlapping designs in `docs/plans/`; one question holds one choice and names the default; a fresh-context subagent reviews the written doc, up to 2 rounds.
- `executor`: a "Decided for you" list in the summary and agent reports; irreversible actions are always escalated, and sub-agents never take them.
- `debug`: external error searches strip hosts, IPs, paths, SQL, tokens, and customer data; a fix over 5 files is asked first.
- `handoff`: claims behind the next step carry `(run, exit 0)`, `(read)`, or `(assumed)`; resume re-checks the unrun ones.
- Repo: `scripts/skill_lint_test.py` checks frontmatter, description and body budgets, referenced paths, qualified skill names, README and `plugin.json` listings, and that each `plugin.json` version matches its changelog.

## [1.7.0] - 2026-10-04

### Changed

- `verifier`: each reviewer's checklist lives in its own `references/review-*.md`, which each reviewer reads itself; `SKILL.md` holds only the flow, the reviewer prompt, and the summary. `scripts/collect-diff.sh` (tested by `collect_diff_test.py`) writes the in-scope diff to a temp file: uncommitted changes, or the session's commits from a confirmed `--base`, or unpushed commits; every untracked file, directories included; whole files outside git. Reviewers get its path; it is rewritten when Phase 0 edits code and deleted after the summary. Contract breaks move to the reuse reviewer, since both search the whole repository; security and test checks read as sub-lists. Severity levels are defined. Reviewers get the user's Phase 0 answers and whether skill or agent files are in review scope, and return a `not_verified` list, which covers a guard that still cannot run outside the repository after its config is copied and a skill the reviewer cannot call. The correctness reviewer alone checks the React rules marked (correctness). Full or slow suites run through `test-runner` when it is available.

### Removed

- `verifier`: the Phase 0 sub-agents, the fresh agent that attacks high-severity fixes, and the design-smell checks.

## [1.6.0] - 2026-10-04

### Changed

- `verifier`: review agents get the diff and the Phase 0 task list, never this session's account of why the code works, and never run as forks. A small diff touching authentication, authorization, payments, secrets, or a data-deleting migration still sends Agent 5 to a fresh agent. Agent 5 flags regenerated snapshot or approved files (`*.snap`, `*.verified.*`) without a planned behavior change, and version ceilings or pins that exclude the registry's current release with no stated reason. A guard the diff adds is run against a sabotaged copy in `$TMPDIR` and must fire; the repository stays untouched. An agent that errors or returns nothing is rerun once, then listed under Not verified. A fix for a high correctness or security finding gets one fresh agent that tries to break it.
- `brainstorming`: in a domain the codebase hasn't handled, the decisions that domain usually gets wrong go on the frontier, since the frontier only holds decisions someone knew to make.
- `conventions`: path globs write bracketed folder names (`[locale]`) as `*`, and each glob is checked with `git ls-files ':(glob)…'` against the layer's file count.
- `handoff`: when `/compact` fits better, the reply ends with a ready-to-paste `/compact <focus>` line.
- Ideas from sangrokjung/claude-forge (MIT): `adversarial-reviewer`, `task-grade-routing`, `blind-spot-pass`, `harness-diet`, `relay`.

## [1.5.0] - 2026-10-04

### Added

- `debug/scripts/hitl-loop.sh`: a repro for bugs only a person can trigger; it prompts the user step by step and prints their observations as `KEY=VALUE` lines.

### Changed

- `debug`: repro sources in a fixed order (test, `curl`, CLI fixture diff, replayed capture, throwaway harness, old-versus-new diff, then the HITL script); the repro is tightened to assert the reported symptom, deterministic and fast, and no theory is built before it has run; it is minimised until every remaining piece is needed. Three to five hypotheses, each with a prediction, shown to the user before testing; performance regressions start from a baseline measurement; a bug with no seam that exercises it as the call site does is reported instead of covered by a shallow test; secrets are redacted in everything shown.
- `brainstorming`: questions go in rounds over the frontier (decisions whose prerequisites are settled), and Understanding has a done criterion; shorter description.
- `verifier`: Phase 0 marks tasks done but `wrong`; Spec (Phase 0) and Review (Phase 1-2) are reported as separate axes, never merged or ranked together; the quality agent flags Feature Envy, Data Clumps, Primitive Obsession, Shotgun Surgery, and Message Chains as judgment calls.
- `refactor`: an interface needs two implementations that exist now; a layer that fails the deletion test is inlined.
- `executor` and `conventions`: a new lint rule, hook, CI step, or check is kept only after it fails on a deliberate violation. `conventions` steps 2 and 3 have done criteria and offer lint rules for mechanical conventions.
- `handoff`, `conventions`, and `fresh-air` are user-invoked only, with descriptions written for the person typing them; `handoff` takes `resume`, and no longer replaces `/compact`: it is for work that leaves this session.
- `writing`: shorter description. Cross-skill calls say "call the Skill tool with" the skill.
- Ideas from mattpocock/skills (MIT): `diagnosing-bugs`, `grilling`, `code-review`, `codebase-design`, `writing-for-agents`, `setup-ts-deep-modules`.

## [1.4.0] - 2026-10-03

### Added

- `writing`, adapted from conorbronsdon/avoid-ai-writing (MIT): writes or checks prose people read (READMEs, docs, design docs, release notes, messages) in write, check, or edit mode; removes chatbot artifacts, inflated vocabulary, narrated candor, negation reveals, hooks, hedge stacks, bold and header overuse, em-dash splices, and diff-narrating docs, with tolerances per register and the writer's voice kept.

### Changed

- `debug`: a test that passes alone and fails in the suite is narrowed to the test that leaves state behind; the bisect worktree gets dependencies and untracked config, and commits that don't build exit 125; similar working code is diffed against the failing path; multi-layer failures are logged at every boundary in one run; three failed fixes stop for a design discussion. Ideas from obra/superpowers `systematic-debugging` (MIT).
- `verifier`: quality flags defensive code the surrounding file doesn't use; tests flag test-only production methods, mocks of the side effect under test, and mocks missing fields of the real API; security lists frontend sinks (`dangerouslySetInnerHTML`, unchecked `href` schemes, tokens in `localStorage`, `message` handlers without an origin check, open redirects); the summary ends with what couldn't be verified. `react-performance.md` adds props copied into state, effect chains, a parent's `onChange` called from an effect, and in-place `.sort()` on props or state.
- `conventions` Update checks that every path, command, and symbol named in the rules, `CLAUDE.md`, `AGENTS.md`, and the README still exists before re-counting patterns. Adapted from Context Architecture by Sergio Azócar (context-architecture.dev, CC BY 4.0), reworded and narrowed to the Update step.

## [1.3.0] - 2026-10-03

### Added

- `debug`: pins the symptom in one line, reproduces it with a command that fails now (a failure rate for intermittent bugs), checks recent changes and runs `git bisect` in a separate worktree, narrows with ranked hypotheses and the cheapest experiment that could disprove each, fixes the cause in the shared path, and keeps the repro as a regression test seen failing before the fix. Asked only why, it stops at the diagnosis.
- `research`: answers technical questions from external sources in rounds, primary sources first, with verbatim quotes for figures, dated sources, visible conflicts, a throwaway probe outside the repo when docs can't settle a deciding claim, and a report with a pick, a cited comparison table, and what to re-verify.
- `test-runner` agent (Haiku): runs a test command or the suite and returns only counts and failures, each with location, trimmed message, cause (`code`, `test`, `env`, `flaky`, `fixture`), and whether reruns pass; it never edits files.

### Changed

- `executor` runs the Phase 4 suite through `test-runner`; `refactor` hands slow baseline and verify runs to it; `brainstorming` sends library and version questions to `research`.

## [1.2.0] - 2026-10-03

### Added

- `conventions`: scans an existing codebase layer by layer (file anatomy, naming beyond the linter, cross-cutting code, errors, data and state, tests), counts each convention's variants, settles clear majorities itself and asks about real splits, then writes path-scoped `.claude/rules/conventions*.md` files with golden files, rules, and don'ts. Update mode checks the changes since the recorded sha.
- `verifier`: the efficiency agent checks React changes against `references/react-performance.md` (waterfalls, bundle, re-renders, rendering, client data, Next.js App Router), skipping memoization rules under React Compiler. It takes a plan path argument, and untracked files in scope join the diff.
- `executor`: takes a plan path argument (a conversation plan still works without a file; several matching plan files are asked about) and an opt-in TDD mode (`tdd` argument, a user request, or the plan): the test is seen failing on the missing behavior before the implementation. In either mode a test must fail when its behavior is removed, and existing tests are never skipped or loosened to get green.

### Changed

- `arc`: daily defaults with the lowest priority; the project's CLAUDE.md and the running skill's templates, formats, limits, and styles win. A direct request is a go-ahead; a go-ahead covers the open recommendations on the current topic and narrows only on an explicit limit; a task given with the invocation starts at once. `git restore` joins the banned commands, `docs/` can be staged on request, and the UI rule applies when the task sets no visual direction. `arc-compact` re-injects the priority line.
- `brainstorming`: approval writes the design doc, replies with its path, and stops. The doc has fixed sections: Goal, Design, Implementation Plan, Assumptions, Verification, Out of scope. One clearly right approach is stated alone instead of padded to 2-3 options. Examples follow the current plan format.
- `plan-auditor`: annotates audit items by reference instead of reprinting the plan (a design doc's items are its Implementation Plan lines and the claims they rest on); FAILs are fixed directly when factual and asked about when they need a decision, and the loop stops when the rest wait on the user. Injected instructions are a labelled FAIL.
- `executor`: sub-agents run lint and tests for their own files only, and the full build runs once at the end; one group, or tasks whose files are unknown, run inline; sub-agent prompts carry the TDD mode and report template.
- `verifier`: reviews this session's own work and says it applies fixes; plan files come from the argument, the conversation, or a match on the diff, never from other checkbox files; a fresh session takes its scope from the plan or asks; a comment stating a shortcut's ceiling is kept.
- `brainstorming`, `plan-auditor`, `executor`: one rule for proper fix versus workaround.

## [1.1.0] - 2026-10-03

### Added

- `arc` code rules: reuse before writing (codebase, stdlib, native platform, installed dependency, then new code; project components outrank native elements in UI), no speculative structure, fix a bug in the shared path after grepping every caller, and a list never cut to save code (trust-boundary validation, data-loss error handling, security, anything requested). Skipped work is reported as `skipped: X, add when Y`; a comment may state a shortcut's ceiling.
- `arc-compact` hook (`SessionStart` on `compact`): re-injects the `arc` rules after compaction when `/arc-kit:arc` was typed earlier in the session.
- `verifier`: the reuse agent flags code the stdlib, a native platform feature, or an installed dependency covers, and a dependency added for what a few lines do; speculative abstraction covers constant config and scaffolding for later; correctness flags a fix applied in one caller while others keep the defect; fixes never remove trust-boundary validation, data-loss error handling, or security checks.

## [1.0.0] - 2026-10-03

First release.

### Added

- `/arc-kit:arc`: session working rules (chat language, scope of a go-ahead, shared-worktree git, docs, comments, commits, migrations, UI), including no placeholders in code and names and strings findable by grep.
- Workflow: `brainstorming` (design dialogue, approval gate, design doc in `docs/plans/`), `plan-auditor` (stress-tests a plan before execution), `executor` (implements it with TDD, sub-agents, and continuous verification), `verifier` (completeness check against the plan, then parallel review for reuse, quality, efficiency, correctness and security, comments, and docs), `handoff` (session handoff file instead of `/compact`).
- `refactor`: pins behavior with characterization tests, maps the contract surface and its consumers, and moves in small verified steps; wide scopes stop for approval first.
- `fresh-air` blocks a project's own skills, commands, and `CLAUDE.md`, and restores them; the `comment-lint` hook flags wrapped, overlong, banner, and narrative comments.
