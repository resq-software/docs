# Function: formatDateOnly()

> **formatDateOnly**(`date`): `string`

Defined in: [packages/helpers/src/formatting/date.ts:144](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/formatting/date.ts#L144)

Formats a date for display without time.

## Parameters

### date

`string` \| `Date`

The date to format.

## Returns

`string`

The formatted date string.

## Example

```ts
formatDateOnly('2023-01-15')
// Returns: "January 15, 2023"
```
