# Function: getHashForBuffer()

> **getHashForBuffer**(`buffer`): `string`

Defined in: [hash.ts:76](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/hash.ts#L76)

Compute a deterministic non-cryptographic 32-bit hash of an `ArrayBuffer`.

Applies the same accumulation as [getHashForString](./getHashForString) over each byte.

## Parameters

### buffer

`ArrayBuffer`

The bytes to hash.

## Returns

`string`

The signed 32-bit hash rendered as a decimal string.
