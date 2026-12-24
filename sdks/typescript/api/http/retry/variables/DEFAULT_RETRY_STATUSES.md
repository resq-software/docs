# Variable: DEFAULT\_RETRY\_STATUSES

> `const` **DEFAULT\_RETRY\_STATUSES**: `ReadonlyArray`\<`number`\>

Defined in: [packages/http/src/retry.ts:242](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L242)

The statuses that 4.0's built-in rule retries: `408`, `429`, `500`, `502`,
`503` and `504`. Any other error status will fail on its first attempt unless
[FetcherOptions.retryOn](../../types/interfaces/FetcherOptions#retryon) says otherwise; failures with no status and a
`2xx` body that could not be read stay retryable.

The 3.x rule is wider (it retries every `5xx`, for one), so this list does
not describe today's default. Use it in `retryOn` to adopt the 4.0 statuses
now, or to extend them without copying the list, as for a CDN that answers
`521`. Checking `status < 400` keeps today's verdict for failures that are
not error statuses (no status, or an unreadable `2xx` body):

```ts
const statuses: ReadonlyArray<number> = [...DEFAULT_RETRY_STATUSES, 521];
retryOn: ({ status, retryableByDefault }) =>
  status === undefined || status < 400
    ? retryableByDefault
    : statuses.includes(status),
```

Frozen, so a caller cannot change it for everyone else. Typed as
`ReadonlyArray<number>` rather than a tuple so `includes(status)` accepts
any status.
