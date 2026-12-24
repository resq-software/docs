# Interface: CLambdaExpr

Defined in: [packages/math/src/ast.ts:240](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/ast.ts#L240)

Compiled lambda; the parameter name is erased in favor of a stack slot.

## Properties

### body

> `readonly` **body**: [`CompiledExpr`](../type-aliases/CompiledExpr)

Defined in: [packages/math/src/ast.ts:243](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/ast.ts#L243)

Compiled body evaluated with the argument pushed onto the stack.

***

### kind

> `readonly` **kind**: `"lambda"`

Defined in: [packages/math/src/ast.ts:241](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/ast.ts#L241)
