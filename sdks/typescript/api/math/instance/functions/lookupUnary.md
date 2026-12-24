# Function: lookupUnary()

> **lookupUnary**(`key`): `UnaryImpl` \| `undefined`

Defined in: [packages/math/src/instance.ts:351](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/instance.ts#L351)

Look up a unary operator implementation.

## Parameters

### key

`number`

A key from [encodeUnary](./encodeUnary).

## Returns

`UnaryImpl` \| `undefined`

The implementation, or `undefined` when no instance is registered.
