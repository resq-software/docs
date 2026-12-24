# Type Alias: PositiveNumber

> **PositiveNumber** = [`Brand`](../../brand/type-aliases/Brand)\<`number`, `"PositiveNumber"`\>

Defined in: [packages/types/src/numeric.ts:65](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/numeric.ts#L65)

A finite real number strictly greater than zero — rates, weights, and scale
factors that may legitimately be fractional (e.g. `0.5` requests/second),
unlike [PositiveInt](./PositiveInt). Mint via [toPositiveNumber](../variables/toPositiveNumber),
[coercePositiveNumber](../variables/coercePositiveNumber), or [isPositiveNumber](../variables/isPositiveNumber).
