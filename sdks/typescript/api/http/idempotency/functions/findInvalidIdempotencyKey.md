# Function: findInvalidIdempotencyKey()

> **findInvalidIdempotencyKey**(`option`, `headers`, `originHeaders`): `string` \| `undefined`

Defined in: [packages/http/src/idempotency.ts:121](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/idempotency.ts#L121)

**`Internal`**

Why the `idempotencyKey` option cannot be used, or `undefined` when it can: a
value that is neither `true` nor a usable string, or one that differs from an
`Idempotency-Key` set by hand in `headers` or `originHeaders`. `true` makes a
new key, which would differ from any hand-set one, so the two are refused
together. The message never quotes a header value or the key.

## Parameters

### option

`unknown`

### headers

`Readonly`\<`Record`\<`string`, `string`\>\> \| `undefined`

### originHeaders

`Readonly`\<`Record`\<`string`, `Readonly`\<`Record`\<`string`, `string`\>\>\>\> \| `undefined`

## Returns

`string` \| `undefined`
