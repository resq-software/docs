# Type Alias: UnitInterval

> **UnitInterval** = [`Brand`](../../brand/type-aliases/Brand)\<`number`, `"UnitInterval"`\>

Defined in: [packages/types/src/numeric.ts:73](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/numeric.ts#L73)

A real number in the **closed** unit interval `[0, 1]` — probabilities, error
rates, fractions, ratios. Both endpoints are valid (`0` and `1` pass);
`±Infinity` and `NaN` do not. Mint via [toUnitInterval](../variables/toUnitInterval),
[coerceUnitInterval](../variables/coerceUnitInterval), or [isUnitInterval](../variables/isUnitInterval).
