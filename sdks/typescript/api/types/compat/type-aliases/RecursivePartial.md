# Type Alias: RecursivePartial\<T\>

> **RecursivePartial**\<`T`\> = [`DeepPartial`](../../object/type-aliases/DeepPartial)\<`T`\>

Defined in: [packages/types/src/compat.ts:38](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/compat.ts#L38)

Legacy alias of [DeepPartial](../../object/type-aliases/DeepPartial) — recursively marks every property
optional. Kept only so code using the `RecursivePartial` name from other
toolkits compiles unchanged; new code should import [DeepPartial](../../object/type-aliases/DeepPartial).

## Type Parameters

### T

`T`

The object type to make deeply optional.
