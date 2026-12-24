# Function: lookupBinary()

> **lookupBinary**(`key`): `BinaryImpl` \| `undefined`

Defined in: [packages/math/src/instance.ts:359](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/instance.ts#L359)

Look up a binary operator implementation.

## Parameters

### key

`number`

A key from [encodeBinary](./encodeBinary).

## Returns

`BinaryImpl` \| `undefined`

The implementation, or `undefined` when no instance is registered.
