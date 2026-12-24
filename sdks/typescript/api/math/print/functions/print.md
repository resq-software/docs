# Function: print()

> **print**(`expr`, `options?`): `string`

Defined in: [packages/math/src/print.ts:225](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/print.ts#L225)

Render an expression AST to readable mathematical notation.

## Parameters

### expr

[`Expr`](../../ast/type-aliases/Expr)

The expression tree to print.

### options?

[`PrintOptions`](../interfaces/PrintOptions)

Optional formatting configuration.

## Returns

`string`

A string representation with minimal parentheses.

## Throws

If the tree nests deeper than the internal limit (200).
