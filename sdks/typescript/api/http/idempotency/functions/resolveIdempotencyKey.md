# Function: resolveIdempotencyKey()

> **resolveIdempotencyKey**(`option`): \{ `key`: `string` \| `undefined`; `ok`: `true`; \} \| \{ `message`: `string`; `ok`: `false`; \}

Defined in: [packages/http/src/idempotency.ts:197](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/idempotency.ts#L197)

**`Internal`**

The call's key: the given string, or a new v4 UUID for `true`. Called once per
run, after [findInvalidIdempotencyKey](./findInvalidIdempotencyKey) accepted the option, so running
the same effect again makes a new key. Fails only when `true` finds no source
of randomness.

## Parameters

### option

`string` \| `true` \| `undefined`

## Returns

\{ `key`: `string` \| `undefined`; `ok`: `true`; \} \| \{ `message`: `string`; `ok`: `false`; \}
