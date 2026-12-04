# Review checklist

Trace each changed path with concrete inputs. Report a defect only with the input or state that triggers it, named in `issue`. Out of scope: style, naming, comments, formatting, performance tuning, and anything in lines the diff didn't touch unless the diff made it wrong.

## Correctness (`correctness`)

1. Edge cases: empty, null, zero, negative, max; off-by-one; inverted condition; wrong order of operations.
2. A bug fixed in one caller while other callers of the same path keep it; grep every caller, name the unfixed ones.
3. A new enum or union value that a `switch`, allowlist, or filter elsewhere lets fall to a wrong default.
4. Error paths: error swallowed or returned as success, a fallback that hides missing data, partial state left behind on failure.
5. One branch skips a side effect the others perform (save, audit, cache invalidation, event).
6. Concurrency: check-then-act, shared mutable state across requests, missing `await`, unobserved fire-and-forget.
7. Migrations: `NOT NULL` on a column with NULLs and no backfill; a `Down` that can't restore what `Up` dropped; a rename or drop the previous release still reads.
8. Placeholders: `// ...`, `// rest of code`, stub bodies, an unrequested `TODO`. Severity `high`.

## Contract (`contract`)

9. A changed exported signature, route, DTO or serialized field, string enum value, event name, or config key whose consumers the diff doesn't update. Search the whole repo, string lookups included.
10. A README command, `.env.example` key, or config template entry the diff renamed or removed without updating it.

## Tests (`tests`)

11. A bug fix with no regression test; a new branch with a nameable plausible regression and no test; an authorization check with no denied-case test.
12. A test that passes whatever the code does: its expected value comes from the code under test, or it mocks the very side effect it verifies.
13. A test deleted, skipped, or loosened, or a snapshot regenerated, without a planned behavior change.

## Dead code (`shape`)

14. Something nothing needs: a function, parameter, option, branch, type, or state no caller, test, or task uses; an interface with one implementation; scaffolding for a feature no task asks for.
15. Reimplementation: new code that an existing helper in the repo, the standard library, or an installed dependency already covers. Grep before claiming it; put the replacement's path in `suggested_fix`.
16. Leftovers: debug output, and suppressions added to get green (`any`, `@ts-ignore`, `# type: ignore`, `!`, `#pragma warning disable`).

Never flag input validation at a trust boundary, error handling that prevents data loss, or a security check as dead code.

## UI (`correctness`, only when the diff touches UI files)

17. A removed signal with no equivalent on the `+` side: `aria-*`, `alt`, label association, focus outline, `tabindex`, `prefers-reduced-motion`.
18. A new list or fetching component with no empty, loading, or error state; a click handler on a `div` or `span` a keyboard can't reach.
19. A shared component, prop, or token changed while a consumer still relies on the old one; check up to 5 consumers.

## React (`correctness`, only when the diff touches React)

20. `{count && <X />}` with a numeric `count`; index keys on a list that reorders; a component defined inside another component; `.sort()` or `.splice()` on props or state; `useState(prop)` for a prop that changes; a fetch in an effect without abort on cleanup; mutable module-level state in server code.
