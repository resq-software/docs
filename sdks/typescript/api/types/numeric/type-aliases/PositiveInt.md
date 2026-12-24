# Type Alias: PositiveInt

> **PositiveInt** = [`Brand`](../../brand/type-aliases/Brand)\<`number`, `"PositiveInt"`\>

Defined in: [packages/types/src/numeric.ts:41](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/numeric.ts#L41)

A finite integer strictly greater than zero (`1, 2, 3, …`). Excludes `0`,
negatives, non-integers, `NaN`, and `±Infinity`. Mint via [toPositiveInt](../variables/toPositiveInt)
(throws on violation), [coercePositiveInt](../variables/coercePositiveInt) (returns `null`), or narrow an
existing `number` with [isPositiveInt](../variables/isPositiveInt).
