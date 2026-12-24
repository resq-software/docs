# Interface: AttemptErrorContext

Defined in: [packages/http/src/types.ts:79](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L79)

What [FetcherOptions.onAttemptError](./FetcherOptions#onattempterror) receives with the attempt's failure.

## Properties

### attempt

> `readonly` **attempt**: `number`

Defined in: [packages/http/src/types.ts:81](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L81)

The attempt that failed, counting from `1`.

***

### retriesLeft

> `readonly` **retriesLeft**: `number`

Defined in: [packages/http/src/types.ts:88](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L88)

How many retries [FetcherOptions.retries](./FetcherOptions#retries) still allows: `retries`
minus the retries already made, so `0` on the last attempt it allows and
`Infinity` when `retries` is. A failure that is not retried leaves it as it
was.

***

### willRetry

> `readonly` **willRetry**: `boolean`

Defined in: [packages/http/src/types.ts:98](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L98)

The retry decision, made before the hook runs: `false` when the failure is
not retried (by the built-in rule or [FetcherOptions.retryOn](./FetcherOptions#retryon), or
because it is final), no retries are left, a `Retry-After` exceeds
[FetcherOptions.maxRetryAfter](./FetcherOptions#maxretryafter), or the wait would end past the
[FetcherOptions.deadline](./FetcherOptions#deadline). `false` is final. `true` means the fetcher
waits and retries, unless the deadline passes or the signal fires first
(the hooks' own time counts toward the deadline).
