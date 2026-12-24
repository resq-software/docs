# Type Alias: Expand\<T\>

> **Expand**\<`T`\> = [`Simplify`](../../object/type-aliases/Simplify)\<`T`\>

Defined in: [packages/types/src/compat.ts:47](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/compat.ts#L47)

Legacy alias of [Simplify](../../object/type-aliases/Simplify) — flattens a type into a single object
literal so IDE tooltips and error messages show the resolved shape instead of
a chain of intersections. Purely cosmetic; assignability is unchanged.

## Type Parameters

### T

`T`

The type to expand for display.
