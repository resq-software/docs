# Interface: KeyWitness

Defined in: [packages/http/src/idempotency.ts:185](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/idempotency.ts#L185)

**`Internal`**

Under `future.strictRetry`, what one run's latest attempt sent, the hops the
fetcher followed itself included: `true` when every request it sent with a
method that is not idempotent carried a usable idempotency key (or it sent
none with such a method), `false` when one went without, and `undefined`
while it has prepared no request at all. It judges the method each request
is sent with, which a client's request step may have changed. One per run,
written by the attempt as it sends (see `witnessingKeys`) and read by the
retry rule once the attempt failed.

## Properties

### keyed

> **keyed**: `boolean` \| `undefined`

Defined in: [packages/http/src/idempotency.ts:186](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/idempotency.ts#L186)
