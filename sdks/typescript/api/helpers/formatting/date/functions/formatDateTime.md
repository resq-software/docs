# Function: formatDateTime()

> **formatDateTime**(`date`): `string`

Defined in: [packages/helpers/src/formatting/date.ts:123](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/formatting/date.ts#L123)

Formats a full date with time for display.

## Parameters

### date

`string` \| `Date`

The date to format.

## Returns

`string`

The formatted date and time string.

## Example

```ts
formatDateTime('2023-01-15T14:30:00Z')
// Returns: "January 15, 2023, 02:30 PM"
```
