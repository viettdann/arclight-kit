---
name: brainstorming
description: "Design before code: turns an idea into an approved design and implementation plan, asking in rounds only the judgment calls the codebase can't answer, then saves a dated design doc under docs/plans/. Use before building a non-trivial feature, component, or architectural change, or when the user describes a multi-step system to create ('I want to build', 'how should I design', 'brainstorm', 'tôi muốn làm', 'thiết kế', 'lên kế hoạch'). Not for a small self-contained change like one helper function."
---

# Brainstorming

Idea → questions → one design-and-plan message → approval → design doc in `docs/plans/`.

## Discovery

- Read the codebase inline with Grep, Glob, and Read. Hand discovery to an Explore agent only when it spans several modules or more than ~15 files with no clear starting point.
- Empty project or stated greenfield: skip discovery, say so.
- Touching one member of a family (endpoint, worker, handler): list its siblings and which share the gap.
- Grep `docs/plans/` for an overlapping design; if one exists, name it and ask whether to build on it.
- Report findings as Verified (anchored: file + symbol or quoted identifier, never line numbers) and Assumed (with why it wasn't checked). A fact one grep or read settles gets checked now, not Assumed. A plan step may rest on an Assumed item only if the user confirms it or it goes in Assumptions.

## Questions

- Before asking, resolve it yourself if the codebase or an external dependency answers it, and state it as a constraint. If every answer leads to the same build, don't ask; take the default and state it. Ask only preference, trade-off, scope, or judgment calls.
- Check the premise once: right problem, cost of doing nothing, real pain or a proxy. Raise doubt in round one only if it exists.
- New domain for the codebase (money, time zones, i18n, uploads, permissions, offline sync): add the decisions that domain usually gets wrong.
- Ask in rounds with AskUserQuestion. Each round holds the frontier: open decisions whose prerequisites are settled. Up to 4 per call, those others depend on first.
  - One question = one choice; alternatives for the same thing are options of one question.
  - Each names the recommended option, why, and the default if nobody decides.
  - A pending lookup blocks only the decisions that depend on it.
- UI feature: settle user steps, inputs and validation, and each screen's loading, empty, failure, success states (`arc-design:ui-interaction` when installed).
- Performance work: record the current measurement and a target number.
- Several approaches fit: give 2-3 with trade-offs, recommendation first. One clearly fits: state it in one line.
- Proper fix first. Take it unasked when small. When it costs far more than a workaround, show both: `Proper fix: X (effort). Workaround: Y (debt).`
- Library choice, versions, support dates, prices: `arc-kit:research` when installed. API surface: installed package source and types, then official docs.
- YAGNI: delete from the design any feature you added that wasn't asked for, isn't in the goals, and isn't a direct consequence of a required feature; name each in one chat line so the user can reinstate it. Nothing deleted, no line.
- Done when the frontier is empty and every fact relied on is Verified or Assumed.

## Dialogue

- User contradicts an earlier answer: name it, list the decisions it invalidates, ask which holds. After the answer, re-present the whole revised design and plan, not patches.
- 3+ turns unclear or "you decide": take the safest default as a decision and move on; with none, narrow scope or defer.
- "Just do it": skip the question rounds; put your defaults in Decisions and present the design and plan at once, one approval. Name hard-to-undo defaults (schema change, breaking API) above the doc block. If the user re-engages with details, return to normal flow.
- User questions a claim: re-run discovery from scratch, lead with "The earlier claim was wrong" if it was, give the corrected anchor, list every decision that inherited it. See `examples/verify-callout.md`.
- Earlier claims are drafts; re-verify before a later step relies on one.

## Design and plan

One message: the doc block exactly as it will be saved (format below), then one approval ask. Chat notes (questions asked, YAGNI deletions, deltas, trade-offs) go outside the block.

Before sending, reread the block and fix:
1. A line saying something stays, is unchanged, or still works, where no Plan step would touch it: delete.
2. An Assumption one grep or read settles: check it now, move it to Decisions or drop it.
3. A Plan line without a check, or a file split over several lines: fix.
4. Rationale beyond a few words an implementer needs: cut.

- Approval is an unambiguous yes in any language (`approved`, `go ahead`, `tiến hành`, `làm đi`). `looks good`, `ok`, or a reply ending in a question is not; ask once.
- Changes at this stage: revise, show the delta, ask again.
- Approval ends the skill: write the doc, reply with its path and "Optional: run `/arc-kit:plan-auditor docs/plans/<file>` to stress-test before execution.", stop. No code this turn, even on `làm đi`.

## Design doc

Path: `${CLAUDE_PROJECT_DIR}/docs/plans/YYYY-MM-DD-<slug>-design.md`, date from `date +%F`, slug = topic lowercased, spaces/underscores → `-`, other chars stripped, max 60, matching `^[a-z0-9-]{1,60}$`, else `untitled`. Pass only the slug to Write, never into a shell command. Not in a writable project root: ask where to save.

```markdown
# <Topic>
## Goal          outcome + the check that proves it (target number for performance)
## Decisions     every settled decision as fact, one line each; cross-file contracts and data flow
## Plan          ordered, exactly one line per changed file: path + exact change (names, signatures, fields, types) + check (every line has one); several changes in one file are sub-bullets of its line; UI lines name loading, empty, failure, success
## Assumptions   unverified facts the plan relies on, each with the command or read that verifies it (omit if empty)
## Verification  `- [ ]` commands or observable results, covering each input and failure mode the Plan handles
```

- Target state only: no exclusions, removals, history, alternatives, or what the code already shows. Wrong: "Removed the subtitle." Right: "The header contains a primary title."
- No rationale, except a few words inside a line where an implementer would otherwise get it wrong.
- Something that stays unchanged appears only if an implementer would otherwise break it, stated as a constraint: "`formatDate()` stays exported; `Report.tsx` uses it."
- Self-contained after `/clear`: full paths, symbols, written-out commands; never "as discussed" or "option B".

`examples/happy-path.md` shows the full exchange and doc (fictional project; discover the real one fresh).
