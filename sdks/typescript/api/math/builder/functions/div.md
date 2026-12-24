# Function: div()

> **div**(`a`, `b`): [`Expr`](../../ast/type-aliases/Expr)

Defined in: [packages/math/src/builder.ts:112](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/builder.ts#L112)

Division: `a ÷ b`. The built node throws DomainError at evaluation when the divisor is `0`.

## Parameters

### a

[`Expr`](../../ast/type-aliases/Expr)

### b

[`Expr`](../../ast/type-aliases/Expr)

## Returns

[`Expr`](../../ast/type-aliases/Expr)
