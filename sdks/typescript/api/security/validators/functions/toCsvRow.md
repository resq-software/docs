# Function: toCsvRow()

> **toCsvRow**(`values`, `options?`): `string`

Defined in: [validators.ts:923](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L923)

Escape and join one row for CSV export.

## Parameters

### values

readonly `unknown`[]

Cell values, in column order.

### options?

Optional dialect settings.

#### delimiter?

`string`

Field separator. Defaults to `","`.

## Returns

`string`

The joined row, without a line terminator.

## Example

```ts
toCsvRow(["Ada Lovelace", "=1+1", 42]);
```
