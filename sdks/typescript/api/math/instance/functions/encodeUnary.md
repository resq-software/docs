# Function: encodeUnary()

> **encodeUnary**(`op`, `sort`): `number`

Defined in: [packages/math/src/instance.ts:107](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/instance.ts#L107)

Encode unary operator and argument sort into a single integer key.

## Parameters

### op

[`UnaryOp`](../../ast/type-aliases/UnaryOp)

The unary operator.

### sort

`"num"` \| `"set"` \| `"bool"` \| `"func"` \| `"record"`

The argument sort.

## Returns

`number`

The packed dispatch key, or `0` if either id is unknown.
