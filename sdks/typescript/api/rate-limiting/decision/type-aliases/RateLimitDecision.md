# Type Alias: RateLimitDecision

> **RateLimitDecision** = *typeof* `RateLimitDecisionSchema.Type`

Defined in: [decision.ts:91](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/decision.ts#L91)

The outcome of a rate-limit check.

A discriminated union on `allowed`:
- `{ allowed: true, remaining, limit, resetAt }` — under the limit; the
  request was counted.
- `{ allowed: false, remaining: 0, limit, resetAt }` — over the limit; the
  request was **not** counted.

Callers narrow with a single check:

## Example

```ts
const decision = await store.check("user:42", 60_000, 100);
if (!decision.allowed) {
  return new Response("Too many requests", {
    status: 429,
    headers: { "RateLimit-Reset": String(decision.resetAt) },
  });
}
```
