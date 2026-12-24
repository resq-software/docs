# Interface: BinderExpr

Defined in: [packages/math/src/ast.ts:98](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/ast.ts#L98)

Binder (sum, product, or quantifier) that binds `bound` over `domain`.

## Properties

### body

> `readonly` **body**: [`Expr`](../type-aliases/Expr)

Defined in: [packages/math/src/ast.ts:110](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/ast.ts#L110)

Evaluated once per domain element with `bound` in scope.

***

### bound

> `readonly` **bound**: `string`

Defined in: [packages/math/src/ast.ts:106](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/ast.ts#L106)

Name introduced into scope for `body` only — it is *not* visible in
`domain`. The evaluator iterates the domain set, binding each element to
this name in turn.

***

### domain

> `readonly` **domain**: [`Expr`](../type-aliases/Expr)

Defined in: [packages/math/src/ast.ts:108](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/ast.ts#L108)

The set to iterate. Must evaluate to a `set`-sorted value, or evaluation throws.

***

### kind

> `readonly` **kind**: `"binder"`

Defined in: [packages/math/src/ast.ts:99](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/ast.ts#L99)

***

### op

> `readonly` **op**: [`BinderOp`](../type-aliases/BinderOp)

Defined in: [packages/math/src/ast.ts:100](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/ast.ts#L100)
