# Function: encodeLogic()

> **encodeLogic**(`op`, `sortL`, `sortR`): `number`

Defined in: [packages/math/src/instance.ts:154](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/instance.ts#L154)

Encode logical operator and left/right sorts into a single integer key.

## Parameters

### op

[`LogicOp`](../../ast/type-aliases/LogicOp)

The logical operator.

### sortL

`"num"` \| `"set"` \| `"bool"` \| `"func"` \| `"record"`

The left operand sort.

### sortR

`"num"` \| `"set"` \| `"bool"` \| `"func"` \| `"record"`

The right operand sort.

## Returns

`number`

The packed dispatch key, or `0` if any id is unknown.
