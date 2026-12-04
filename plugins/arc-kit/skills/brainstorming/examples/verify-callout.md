# Example: Claim Called Out

> Fictional project; paths and symbols are illustrative.

Task: HMAC check on the ADO webhook `/api/automation/webhooks/ado`. Discovery claimed "a shared HMAC helper exists"; the design reused it.

## User

> wait, where do we use HMAC already? I don't think we do.

## Reply (after re-running discovery from scratch)

> The earlier claim was wrong. No module in `server/src` calls `crypto.createHmac` or `crypto.timingSafeEqual`. `verifyAdoSignature()` in `server/src/routes/automation.ts` is a stub returning `true`.
>
> Verified:
> - Route in `automationRoutes`, `server/src/routes/automation.ts`
> - Stub `verifyAdoSignature()`, same file
> - `ADO_WEBHOOK_SECRET` in the env schema, `server/src/config/env.ts`
>
> Assumed:
> - ADO signs the raw body with HMAC-SHA256: confirm in the service-hooks docs
>
> Invalidated: "reuse HMAC helper" decision and the "extract shared HMAC util" plan line. Replacement: implement `verifyAdoSignature()` with `crypto.createHmac` + `crypto.timingSafeEqual`; add a unit test and an integration test posting signed and unsigned payloads.
>
> [revised design and plan, one block]
