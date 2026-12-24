# Function: lookupRel()

> **lookupRel**(`key`): `RelImpl` \| `undefined`

Defined in: [packages/math/src/instance.ts:367](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/instance.ts#L367)

Look up a relational operator implementation.

## Parameters

### key

`number`

A key from [encodeRel](./encodeRel).

## Returns

`RelImpl` \| `undefined`

The implementation, or `undefined` when no instance is registered.
