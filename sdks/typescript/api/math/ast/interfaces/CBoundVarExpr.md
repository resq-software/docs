# Interface: CBoundVarExpr

Defined in: [packages/math/src/ast.ts:181](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/ast.ts#L181)

Bound variable addressed by its De Bruijn index into the value stack.

## Properties

### index

> `readonly` **index**: `number`

Defined in: [packages/math/src/ast.ts:188](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/ast.ts#L188)

Stack offset from the top; index 0 is the innermost binding. Must be less
than the live stack depth at evaluation — an out-of-range index (a sign of
a malformed tree) raises a `StackError`.

***

### kind

> `readonly` **kind**: `"bound_var"`

Defined in: [packages/math/src/ast.ts:182](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/ast.ts#L182)
