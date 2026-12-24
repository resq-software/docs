# Function: carriesUsableIdempotencyKey()

> **carriesUsableIdempotencyKey**(`headers`): `boolean`

Defined in: [packages/http/src/idempotency.ts:168](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/idempotency.ts#L168)

**`Internal`**

Whether a request's headers, as it is about to be sent, carry an
`Idempotency-Key` a server can use: printable ASCII with no space at either
end, as the option's own string must be. Effect stores header names in lower
case and keeps the last value set, so this is the value on the wire.

## Parameters

### headers

`Readonly`\<`Record`\<`string`, `string`\>\>

## Returns

`boolean`
