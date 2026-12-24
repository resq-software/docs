# Type Alias: NonNegativeInt

> **NonNegativeInt** = [`Brand`](../../brand/type-aliases/Brand)\<`number`, `"NonNegativeInt"`\>

Defined in: [packages/types/src/numeric.ts:48](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/numeric.ts#L48)

A finite integer greater than or equal to zero (`0, 1, 2, …`). Differs from
[PositiveInt](./PositiveInt) only in admitting `0`. Mint via [toNonNegativeInt](../variables/toNonNegativeInt),
[coerceNonNegativeInt](../variables/coerceNonNegativeInt), or [isNonNegativeInt](../variables/isNonNegativeInt).
