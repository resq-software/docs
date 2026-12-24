# Function: formatNumber()

> **formatNumber**(`num`): `string`

Defined in: [packages/helpers/src/formatting/number.ts:48](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/formatting/number.ts#L48)

Format a number with US-English thousands separators using
`Intl.NumberFormat` (default options).

Note: `Intl.NumberFormat` applies its own locale rounding for
presentation — by default it caps fraction digits at 3 for
non-integer values. Pass `Intl.NumberFormat` directly when you
need precise control over `minimumFractionDigits` /
`maximumFractionDigits`.

## Parameters

### num

`number`

The number to format. `NaN` and `Infinity` are formatted
  per the runtime's `Intl` implementation (typically `"NaN"` / `"∞"`).

## Returns

`string`

A locale-formatted string, e.g. `formatNumber(1234567)` →
  `"1,234,567"`.

## Example

```ts
formatNumber(1234567);   // → "1,234,567"
formatNumber(0);         // → "0"
formatNumber(0.5);       // → "0.5"
```
