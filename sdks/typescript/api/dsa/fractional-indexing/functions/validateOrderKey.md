# Function: validateOrderKey()

> **validateOrderKey**(`key`): `void`

Defined in: [fractional-indexing.ts:77](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/fractional-indexing.ts#L77)

Throws if `key` is not a canonical order key: every character must be one of
the base-62 digits `0-9A-Za-z`, the integer part must be well-formed, and a
fractional part must not end in a zero.

## Parameters

### key

`string`

## Returns

`void`
