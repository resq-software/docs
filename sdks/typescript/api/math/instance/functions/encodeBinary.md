# Function: encodeBinary()

> **encodeBinary**(`op`, `sortL`, `sortR`): `number`

Defined in: [packages/math/src/instance.ts:122](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/instance.ts#L122)

Encode binary operator and left/right sorts into a single integer key.

## Parameters

### op

[`BinaryOp`](../../ast/type-aliases/BinaryOp)

The binary operator.

### sortL

`"num"` \| `"set"` \| `"bool"` \| `"func"` \| `"record"`

The left operand sort.

### sortR

`"num"` \| `"set"` \| `"bool"` \| `"func"` \| `"record"`

The right operand sort.

## Returns

`number`

The packed dispatch key, or `0` if any id is unknown.
