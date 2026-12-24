# Type Alias: Simplify\<T\>

> **Simplify**\<`T`\> = `{ [K in keyof T]: T[K] }` & `object`

Defined in: [packages/types/src/object.ts:43](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/object.ts#L43)

Flatten intersections and mapped types into a single object literal so hover
tooltips and error messages show `{ a: 1; b: 2 }` instead of
`A & B & Omit<…>`. No effect on assignability — purely cosmetic, but it makes
complex branded/derived types readable.

## Type Parameters

### T

`T`
