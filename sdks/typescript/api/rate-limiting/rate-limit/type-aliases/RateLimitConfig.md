# Type Alias: RateLimitConfig

> **RateLimitConfig** = *typeof* `RateLimitConfigSchema.Type`

Defined in: [rate-limit.ts:69](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/rate-limit.ts#L69)

TypeScript type inferred from [RateLimitConfigSchema](../variables/RateLimitConfigSchema).

The static type only guarantees `number`; the positive-integer bounds on
`windowMs`/`maxRequests` are enforced solely by decoding through the schema,
so trust these fields only after validation, not when hand-constructing the
object.
