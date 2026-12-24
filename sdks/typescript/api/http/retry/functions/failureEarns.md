# Function: failureEarns()

> **failureEarns**(`error`, `strictRetry`): `boolean`

Defined in: [packages/http/src/retry.ts:421](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L421)

**`Internal`**

Whether a call that failed with `error` earns retry-budget tokens: the
service answered, and properly. A status failure earns when
[statusEarns](./statusEarns) says so; a `2xx` body that was not JSON or did not match
the schema earns too, since the service did answer. Every other failure
(no answer, a timeout, the deadline, the signal, a refusal before any send
or at a redirect hop, a body over the limits) earns nothing.

## Parameters

### error

[`AttemptFailure`](../type-aliases/AttemptFailure)

### strictRetry

`boolean`

## Returns

`boolean`
