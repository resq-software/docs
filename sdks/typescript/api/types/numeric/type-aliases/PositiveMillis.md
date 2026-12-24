# Type Alias: PositiveMillis

> **PositiveMillis** = [`Brand`](../../brand/type-aliases/Brand)\<`number`, `"PositiveMillis"`\>

Defined in: [packages/types/src/numeric.ts:57](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/numeric.ts#L57)

A finite duration in milliseconds, strictly greater than zero. Fractional
values are allowed (the brand only enforces finite-and-positive, not integer);
the millisecond unit is a convention the brand name carries, not a runtime
check. Mint via [toPositiveMillis](../variables/toPositiveMillis), [coercePositiveMillis](../variables/coercePositiveMillis), or
[isPositiveMillis](../variables/isPositiveMillis).
