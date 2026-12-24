# Function: assertNever()

> **assertNever**(`value`): `never`

Defined in: [packages/math/src/\_assert.ts:33](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/_assert.ts#L33)

Assert that a code path is unreachable. Placing this in a `switch` default arm
makes the compiler reject the switch if any union member is left unhandled,
because a non-`never` value cannot be passed here.

## Parameters

### value

`never`

The value the type system has narrowed to `never`.

## Returns

`never`

## Throws

Always, if somehow reached at runtime (e.g. untyped input).
