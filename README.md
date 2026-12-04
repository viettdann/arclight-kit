# arclight-kit

Claude Code marketplace with three plugins:

- `arc-design`: UI design, redesign, restyle, rendering checks, interaction rules, and state-check audits.
- `arc-kit`: daily session defaults (`arc`), standalone planning and review skills, supervise, debug, research, writing, handoff, task-brief, security-audit, refactor, conventions, fresh-air, the `test-runner`, `worker`, `reviewer`, and `security-reader` agents, and the comment-lint, test-guard, arc-compact, destructive-guard, and agent-git-guard hooks.
- `mgi-kit`: MGI .NET, TypeScript, Azure and Azure DevOps skills (API breaking change detection, .NET version upgrades, EF Core query review, Azure Pipelines YAML and failed runs, work item briefs, live Azure diagnostics, read-only task briefs for another agent) and the `dotnet-guard` hook.

## Which skill

| Situation | Skill |
| --- | --- |
| Nothing exists yet: new page, screen, or project; tokens, themes, dark mode, `DESIGN.md` | `arc-design:design` |
| It exists and you want a new look (new style or direction), keeping content, URLs, and behavior | `arc-design:redesign` |
| It exists and looks generated; keep the layout, remove the AI tells | `arc-design:restyle` |
| A page runs; measure what breaks when it renders: overflow, clipped or overlapping text, contrast per theme, focus, names, targets, images, JS errors | `arc-design:ui-check` |
| Behavior and states: forms, tables, overlays, feedback, agent UI, destructive actions, settings, motion | `arc-design:ui-interaction` (used alongside the others) |
| A control does nothing or the wrong thing; a shared store action changed: trace each handler's state writes against what its label promises | `arc-design:state-check` |
| Session start in a project without your own CLAUDE.md: load the daily defaults (chat language, scope of a go-ahead, shared-worktree git, docs, comments, commits, reuse and minimal code, migrations, UI). Lowest priority: the project's CLAUDE.md and the running skill win; reloaded after compaction | `/arc-kit:arc` (user-invoked only) |
| Non-trivial feature or design decision before any code | `arc-kit:brainstorming` |
| A plan exists; stress-test it before executing | `arc-kit:plan-auditor` |
| A plan exists (file or chat); implement it step by step with sub-agents and verification; `tdd` turns on test-first | `arc-kit:executor` |
| A plan exists (file or chat) and cheaper models should build it under Opus review: Opus routes each task group to a Haiku, Sonnet, or Opus worker by difficulty, reviews every diff (inline unless it is large), escalates a group after two failed attempts at a tier, then runs the verifier's completeness check and closes its gaps itself; `haiku`, `sonnet`, or `opus` sets the starting tier | `arc-kit:supervise` |
| Something errors, crashes, returns the wrong result, or regressed: reproduce, narrow with ranked hypotheses, fix the cause, keep a regression test | `arc-kit:debug` |
| Compare libraries, tools, or approaches, or check a current version, limit, price, CVE, or support date, with a source behind every figure | `arc-kit:research` |
| Write or check prose people read (README, docs, design docs, release notes, messages): remove autopilot patterns, keep the writer's voice | `arc-kit:writing` |
| Restructure existing code without changing behavior: extract, rename, split, reduce complexity, remove duplication | `arc-kit:refactor` |
| This session's work is done or about to be committed: completeness check, then review and fixes | `arc-kit:verifier` |
| Work has to continue somewhere this session can't follow (a later session after `/clear`, another repo or harness, a colleague, a forked side task); `resume` picks it up. Same task in this session with a full context: `/compact <what to keep>` instead | `/arc-kit:handoff` (user-invoked only) |
| Existing codebase: write its unwritten conventions into path-scoped `.claude/rules/` files so new code matches, or refresh them | `/arc-kit:conventions` (user-invoked only) |
| Block a project's own skills, commands, and CLAUDE.md, or restore them | `/arc-kit:fresh-air` (user-invoked only) |
| Before handing optimize, refactor, migration, or fix work to another agent: scan only the code the task touches and brief it (scope, contracts, confirmed and suspected weak points, decisions with defaults, done conditions) without trying anything or wandering into infra | `/arc-kit:task-brief` (user-invoked only) |
| Security audit of a whole repository, some paths, or a diff: coverage ledger, hunters per unit, a fresh verifier refuting every candidate, `findings.json` and a report. Reads source only, runs nothing; leads that need running code come back as `needs_validation` with a test for you to run | `/arc-kit:security-audit` (user-invoked only) |
| ASP.NET controller or DTO change: check it against its TypeScript/JavaScript consumers | `mgi-kit:api-contract` |
| Move a .NET solution to a newer target framework with its packages, SDK pin, Docker images, and CI, or Azure Functions from in-process to isolated | `mgi-kit:dotnet-upgrade` |
| An EF Core endpoint or job is slow or runs too many queries, or a query or model change is about to merge: N+1, in-memory filtering, saves in loops, Include explosion, index-defeating predicates, paging, tracking, overlapping contexts | `mgi-kit:efcore-review` |
| Write, optimize, review, or preview Azure DevOps pipeline YAML and templates; a pipeline that doesn't trigger, skips a stage, or fails at expansion; why a run failed | `mgi-kit:ado-pipelines-advisor` |
| Start work from an Azure DevOps work item: the current ask, repro, parent context, merged PRs, attachments | `mgi-kit:ado-work-item` |
| An Azure app, function, container, or PostgreSQL server misbehaving live, or an audit of what is failing, at risk, unlogged, or costing more across a tenant | `mgi-kit:azure-diagnose` |
| The MGI .NET/Azure version of `arc-kit:task-brief`, same brief format: scan only the code a task touches and brief another agent | `/mgi-kit:work-brief` (user-invoked only) |

`design` combines a **profile** (tool or marketing: density, type size, depth) with an optional **style** (visual language):

| Style | For |
| --- | --- |
| `minimal` | Calm, document-like, Notion/Linear feel; tool or marketing |
| `premium` | Premium consumer, soft radii, diffused depth, slow motion; marketing |
| `brutalist` | Swiss print, terminal, or poster; visible grid, zero ornament; tool or marketing |
| `cinematic` | Immersive, scroll-paced storytelling, viewport-scale type, full-bleed imagery, dark tech; marketing |
| `playful` | Bubbly or neo-brutal, saturated multi-hue palette, chunky type, springs; marketing or consumer app |
| `technical` | Dark layered canvas, one warm accent, small radii, flat surfaces, sourced measured numbers and real code as proof; marketing |
| `glass` | Smoky glass panes with lit edges, depth as thickness, one state; tool (marketing secondary) |
| `print` | Two spot inks, no black, overprint, grain, heavy grotesk over a text serif; marketing |
| `gallery` | Limewash paper, light serif, wall labels, card stock, one cool slate; marketing |

No style named → the profile alone is the direction. Surface materials (solid and hairline, shadow, glass, scrim, gradient, texture) are shared by every style in `design/references/materials.md`; glass is a material for floating layers; the `glass` style makes in-page panes glass.

## Install

```bash
claude plugin marketplace add viettdann/arclight-kit
claude plugin install arc-design@arclight-kit
claude plugin install arc-kit@arclight-kit
claude plugin install mgi-kit@arclight-kit
```

Install any one alone; none depends on another. `arc-kit:refactor` and `arc-kit:verifier` run `mgi-kit:api-contract` when both are installed. Upgrading from `arclight`: `claude plugin uninstall arclight@arclight-kit` first.

Optional runtimes: `node` for `design`'s contrast checker, Node 22+ and Chrome, Chromium, or Edge for the screenshot script (`restyle` and `redesign` check the rendered page with it, `design` uses it when asked), the same for `ui-check` (it needs a running page or a static file), `python3` for `restyle`'s tell scanner and `redesign`'s preserve check, Python 3.11+ for `ado-pipelines-advisor`'s scripts (the live ones need `AZURE_DEVOPS_EXT_PAT` or `az login`), `python3` for `mgi-kit`'s `dotnet-guard` hook. Without them the skills still work and say what wasn't machine-checked. `arc-kit` needs `python3` for the comment-lint, test-guard, destructive-guard, and agent-git-guard hooks and `fresh-air`; without it, `worker` and `reviewer` can't run Bash.

## Agents

`arc-kit` ships `test-runner`: it runs a test command or the suite and returns only the counts and each failure with its location, message, likely cause, and whether a rerun passes, so long test output stays out of the main context; the report stays under 80 lines, grouping failures that share a cause. It reports and never fixes. `executor` (Phase 4) and `refactor` (baseline and verify) hand slow or full runs to it.

`supervise` dispatches to two more agents. `worker` implements one task packet: it edits only the files it owns, fixes errors in code its change touched, reports every other failure with whether its change caused it, undoes its work by hand or from a backup the supervisor took, and returns a fixed report or stops as blocked instead of guessing; the supervisor sets its model per call (Haiku high, Sonnet high, Opus medium, or Opus high for escalations and rewrites). `reviewer` (Opus, medium, no Edit or Write tool), spawned only for diffs too large to review inline, checks one group's diff against its backup and acceptance criteria and returns `accept`, `fix` with `file:line` findings, or `rewrite`. Both run only read-only git, enforced by the `agent-git-guard` hook.

## Hooks

`arc-kit` registers `comment-lint` (`PostToolUse` on `Edit|Write`): it flags newly added comments that are wrapped across lines, longer than 200 columns, banners or dividers, multi-line `/* */` blocks, or narrative Markdown headings (`Rationale`, `Background`, `Alternatives`), and exits 2 so Claude fixes them. It reports once per tool call even if the same script version is registered elsewhere (e.g. `~/.claude/settings.json`); check active hooks with `/hooks`.

| Option | Default | Effect |
| --- | --- | --- |
| `comment_lint_enabled` | `true` | Turn the hook off without disabling the plugin. |
| `test_guard_enabled` | `true` | Turn the test guard off without disabling the plugin. |
| `destructive_guard_enabled` | `false` | Turn on the destructive-command guard. |

Set them in `/config` or when enabling the plugin. Tests: `python3 plugins/arc-kit/scripts/comment_lint_test.py`.

`arc-kit` also registers `test-guard` (`PostToolUse` on `Edit|Write`), on by default. When an edit adds test cases to a code file named as a test (`a_test.py`, `test_a.py`, `a.test.ts`, `a.spec.js`, `ParserTests.cs`, `ParserTest.java`), it lists each new case (`def test_*`, `it(`/`test(`, `func Test*`, `[Fact]`/`[Test]`, `@Test`, `#[test]`, PHP `#[Test]`, Swift `func test*`, RSpec `it`) and exits 2 so Claude deletes the junk ones (a constant or string copied from the code, markup or style, only that a call happened, framework behavior) and names the regression each kept test catches; no test is a valid outcome, and the project's existing tests are not a reason to add one. A case counts as new only when its name occurs more often than before the edit (for `Write`, the file Claude Code reports as replaced, else `HEAD`), so editing, renaming, or moving an existing case doesn't trigger it, and each case is asked about once per session. Rust unit tests inside `src/*.rs` and multi-line `test.each` tables are not detected. Tests: `python3 plugins/arc-kit/scripts/test_guard_test.py`.

`arc-kit` also registers `destructive-guard` (`PreToolUse` on `Bash`), off by default. It splits compound commands, including `$( )`, backticks, `bash -c` (and `-lc`), and wrappers such as `sudo`, `timeout`, and `xargs`, and treats heredoc bodies as data. It blocks recursive `rm` or `find -delete` of `/`, `~`, `$HOME`, or `..`, `${IFS}` tricks, and base64 piped into a shell. It asks first for other recursive `rm` and `find -delete`, `rsync --delete`, git discards (`reset --hard`, `checkout .`, `restore`, `clean -f`, `stash drop`, `branch -D`), SQL `DROP`/`TRUNCATE`/`DELETE` without `WHERE` sent to a SQL client, `docker system|image|container|network|builder prune`, `docker volume rm|prune`, `docker rm -f`, `docker compose down -v`, `kubectl delete`, `terraform destroy`, `chmod -R 777`, `dd of=/dev/`, and `mkfs`. `git push` is never checked. Deleting build artifacts by relative path and temp paths goes through without a prompt. Turn it on with `destructive_guard_enabled`; when off, the hook exits before starting Python. Tests: `python3 plugins/arc-kit/scripts/destructive_guard_test.py`.

`arc-kit` also registers `agent-git-guard` (`PreToolUse` on `Bash` and the edit tools), always on. Inside the `arc-kit:worker` and `arc-kit:reviewer` subagents it allows only read-only git (`status`, `diff`, `log`, `show`, `blame`, `grep`, `ls-files`, `ls-tree`, `cat-file`, `rev-parse`, `rev-list`, `merge-base`, `describe`, `shortlog`, `show-ref`, `for-each-ref`, `name-rev`, and the listing forms of `branch`, `remote`, `reflog`, and `config`) and denies every other git command, `stash` in every form included. It also denies `-c` and `--config-env`, `GIT_*` and `PAGER` assignments and `HOME` or `XDG_CONFIG_HOME` in front of git, `--output` and `--ext-diff` (abbreviations included), `git grep -O`, a command name built from a substitution, aliases for git, `git-*` helpers such as `git-stash`, and git launched by `find -exec`, `xargs`, `watch`, `parallel`, `env -S`, and similar launchers, including a command line passed to them as one argument. On `Bash` and on `Edit`, `Write`, `MultiEdit`, and `NotebookEdit` it keeps both agents out of `.git/`, `~/.gitconfig`, and `~/.config/git/`, since writing those rewires what read-only git runs. The denial tells the agent to report the command to the supervisor and stop. It walks commands with `destructive-guard`'s parser and walker, so `cd x && git stash`, `bash -c`, `eval`, `$( )`, and wrappers are caught the same way in both hooks; git run from a script file or another interpreter (`python -c`) is not. Your own commands and other agents' are never checked: a `sh` filter on the agent type exits before starting Python. For the two agents it fails closed: if the guard can't run, the command is blocked. Tests: `python3 plugins/arc-kit/scripts/agent_git_guard_test.py`.

`arc-kit` also registers `arc-compact` (`SessionStart` on `compact`): when `/arc-kit:arc` was typed earlier in the session, it re-injects the `arc` rules after compaction; otherwise it prints nothing. It needs `sh`, `sed`, and `grep`.

`mgi-kit` registers `dotnet-guard` (`PostToolUse` on `Edit|Write`), on by default (`dotnet_guard_enabled`). When an edit adds a line that hides a failure instead of fixing it, it lists each one and exits 2 so Claude undoes it and fixes the cause, or keeps it with a commented reason and tells you: in C#, a skipped test (`[Fact(Skip = ...)]`, `[Ignore]`, `[Explicit]`, `Assert.Inconclusive`), `#pragma warning disable`, `[SuppressMessage]`, `#nullable disable`, an empty `catch`, and `Thread.Sleep` or `Task.Delay` in a test project; in project, `.props`, and `.targets` files, `<NoWarn>` or a `NoWarn` attribute, `<WarningsNotAsErrors>`, `TreatWarningsAsErrors` false, `Nullable` disable, analyzers turned off, `VersionOverride`, and central package management turned off; in `.editorconfig` and `.globalconfig`, a diagnostic severity lowered to `none`, `silent`, or `suggestion`. A line counts as new only when it occurs more often than before the edit (for `Write`, the replaced file, else `HEAD`), so moving or editing around an existing suppression doesn't trigger it, and each line is flagged once per session. `bin/`, `obj/`, and generated files are skipped; a `sh` filter on the file name exits before starting Python for other files. Tests: `python3 plugins/mgi-kit/scripts/dotnet_guard_test.py`.

## Checks

`python3 scripts/skill_lint_test.py` checks every skill and agent: frontmatter, name format, description and body budgets (the skill menu counts `description` and `when_to_use` together), a "Use when" trigger and a "Not for" exclusion on every model-invoked skill, no tag-like `<...>` in descriptions, links that stay inside the skill and at most one directory deep, referenced paths, qualified skill names, README and `plugin.json` listings, `marketplace.json` matching each `plugin.json`, and that each `plugin.json` version matches its changelog. `python3 plugins/arc-design/skills/restyle/scripts/scan_tells_test.py` and `python3 plugins/arc-kit/skills/verifier/scripts/collect_diff_test.py`, and `python3 plugins/arc-kit/skills/supervise/scripts/snapshot_test.py` cover their scripts.

Writing a skill: the description is the only text the runtime routes on, so put the user's own words in it (symptoms, error codes, file names, quoted requests) and partition it from its siblings on the real difference, with the matching "Not for" in both. In the body, write the decisions a model gets wrong without the skill and cut what it already does unaided; prefer "when A, do B, never C, check D" tables over lists of options, end with a fixed output shape, add stop conditions so it doesn't over-apply, make it report checks as they actually ran, have it discover paths in the repo instead of asking for them, and keep rare or expensive paths in `references/` behind a pointer. A rule with an "unless" or "except" clause gets argued back open; give the exception its own row with its own condition. Before adding or cutting a rule, run the same prompt several times with and without it: if the run without it doesn't show the failure, the rule is cost, not guidance, and one run proves nothing either way.

## Changes

Each plugin keeps its own changelog: [`arc-design`](plugins/arc-design/CHANGELOG.md), [`arc-kit`](plugins/arc-kit/CHANGELOG.md), [`mgi-kit`](plugins/mgi-kit/CHANGELOG.md).
