# Example: Happy Path

> Fictional Hono/Bun project; paths and symbols are illustrative.

## User

> Add a rate limiter to our Hono API. Each IP capped at some reasonable amount per minute across all endpoints.

## Discovery (inline Grep/Read)

Verified:
- Entry `server/src/main.ts`, middleware chain uses CORS + `authMiddleware`
- No `rateLimit|throttle` anywhere; no Redis in `server/package.json`
- Pino via `createLogger()` in `server/src/lib/logger.ts`

Assumed:
- Single-node deployment: no deploy config in repo
- Client IP from `x-forwarded-for`

Not asked: storage. No shared store installed → in-memory.

## Round 1 (AskUserQuestion, 2 questions)

1. Algorithm: sliding window (recommended: no 2x burst at boundaries) / fixed window. Default: sliding.
2. Cap per IP per minute: 60 (recommended default) / 30 / 120.

User: "Sliding window, 30 a minute."

## Design and plan (one message)

```markdown
# IP rate limiter
## Goal
Over 30 requests per IP in 60s get 429; `bun test rateLimit` and `bun test rateLimit.integration` pass.
## Decisions
- Sliding window, 30 requests per IP per 60s, in-memory `Map<string, number[]>`.
- Client IP: first value of `x-forwarded-for`, else `c.env.remoteAddr`.
- 429 carries `Retry-After`; limit hits log at `warn` via `createLogger()` with `{ ip, path, count }`.
- Applies to every route, registered before routes in `server/src/main.ts`.
## Plan
1. `server/src/middleware/rateLimit.ts` (new): export `rateLimitMiddleware({ limit, windowMs, now })` returning Hono middleware. Check: `bun test rateLimit`
2. `server/src/middleware/rateLimit.test.ts` (new): fake clock; requests 1-30 pass, 31 gets 429, window rolls after 60s. Check: `bun test rateLimit`
3. `server/src/main.ts`: `app.use(rateLimitMiddleware({ limit: 30, windowMs: 60_000 }))` before route registration. Check: `bun test rateLimit.integration`
4. `server/tests/rateLimit.integration.test.ts` (new): 31 real requests in 60s, 31st is 429. Check: `bun test rateLimit.integration`
## Assumptions
- Single-node deployment: the deploy config lives outside this repo; confirm with the ops owner that no load balancer fronts the server.
## Verification
- [ ] Both test commands pass; `tsc --noEmit` and `biome check` pass
- [ ] The 31st request from one IP inside 60s returns 429 with `Retry-After`; a request after the window passes
```

Approve this plan?

User: "Làm đi."

## Reply

Writes the block above to `docs/plans/2026-03-14-ip-rate-limiter-design.md`, then:

> Saved to `docs/plans/2026-03-14-ip-rate-limiter-design.md`. Optional: run `/arc-kit:plan-auditor docs/plans/2026-03-14-ip-rate-limiter-design.md` to stress-test before execution.

No code this turn.
