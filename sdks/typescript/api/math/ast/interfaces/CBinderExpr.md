# Interface: CBinderExpr

Defined in: [packages/math/src/ast.ts:223](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/ast.ts#L223)

Compiled binder; the bound name is erased in favor of stack indices.

## Properties

### body

> `readonly` **body**: [`CompiledExpr`](../type-aliases/CompiledExpr)

Defined in: [packages/math/src/ast.ts:228](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/ast.ts#L228)

Body where the bound name is replaced by index lookups.

***

### domain

> `readonly` **domain**: [`CompiledExpr`](../type-aliases/CompiledExpr)

Defined in: [packages/math/src/ast.ts:226](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/ast.ts#L226)

***

### kind

> `readonly` **kind**: `"binder"`

Defined in: [packages/math/src/ast.ts:224](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/ast.ts#L224)

***

### op

> `readonly` **op**: [`BinderOp`](../type-aliases/BinderOp)

Defined in: [packages/math/src/ast.ts:225](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/ast.ts#L225)
