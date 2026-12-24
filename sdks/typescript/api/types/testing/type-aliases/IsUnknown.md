# Type Alias: IsUnknown\<T\>

> **IsUnknown**\<`T`\> = [`IsAny`](./IsAny)\<`T`\> *extends* `true` ? `false` : `unknown` *extends* `T` ? `true` : `false`

Defined in: [packages/types/src/testing.ts:84](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/testing.ts#L84)

`true` only for the `unknown` type (and not for `any`).

## Type Parameters

### T

`T`
