# Function: getHashForObject()

> **getHashForObject**(`obj`): `string`

Defined in: [hash.ts:64](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/hash.ts#L64)

Hash an arbitrary value by serializing it to JSON and hashing the result.

Key ordering follows `JSON.stringify`, so two structurally equal objects with
differently ordered keys can hash differently.

## Parameters

### obj

`unknown`

Any JSON-serializable value.

## Returns

`string`

The 32-bit hash of the serialized form, as a decimal string.

## Throws

When `obj` cannot be serialized: a circular
  reference or a `BigInt` makes `JSON.stringify` throw, and a value
  that stringifies to `undefined` (a bare function, `symbol`, or
  `undefined`) makes the downstream `.length` access throw.
