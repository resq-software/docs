# Type Alias: IsUnion\<T, U\>

> **IsUnion**\<`T`, `U`\> = \[`T`\] *extends* \[`never`\] ? `false` : `T` *extends* `unknown` ? \[`U`\] *extends* \[`T`\] ? `false` : `true` : `never`

Defined in: [packages/types/src/collection.ts:103](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/collection.ts#L103)

`true` when `T` is a union of two or more distinct members. `boolean` counts —
it is `true | false` internally, so `IsUnion<boolean>` is `true`. `never` is
not a union (`IsUnion<never>` is `false`). The `U` parameter is an internal
accumulator that preserves the original union while `T` distributes; do not
pass it.

## Type Parameters

### T

`T`

### U

`U` = `T`
