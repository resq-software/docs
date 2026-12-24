# Function: statusEarns()

> **statusEarns**(`status`, `strictRetry`): `boolean`

Defined in: [packages/http/src/retry.ts:408](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L408)

**`Internal`**

Whether a call that ended with `status` earns retry-budget tokens: the
built-in rule does not retry that status. Today's rule retries a `429` and
every `5xx`; 4.0's, under `future.strictRetry`, the statuses in
[DEFAULT\_RETRY\_STATUSES](../variables/DEFAULT_RETRY_STATUSES). Those are what a struggling service answers,
so they earn nothing.

## Parameters

### status

`number`

### strictRetry

`boolean`

## Returns

`boolean`
