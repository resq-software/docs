# Function: formatBytes()

> **formatBytes**(`bytes`): `string`

Defined in: [packages/helpers/src/formatting/number.ts:76](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/formatting/number.ts#L76)

Format a byte count as a binary-prefixed human-readable string
(Bytes / KB / MB / GB / TB), where one KB = 1024 Bytes.

Note: the unit suffixes use SI symbols for binary prefixes, which is
the historical convention rather than IEC's KiB/MiB/… Pick whichever
matches your product surface and stick with it.

## Parameters

### bytes

`number`

Byte count. `0`, negative, `NaN`, and non-finite inputs
  all return `"0 Bytes"`. Values at or beyond 1 PiB are clamped to the
  largest available unit (`TB`) rather than overflowing the unit table.

## Returns

`string`

Human-readable size to two decimal places, e.g. `"1.5 MB"`. A value
  that rounds up to 1024 of a unit is promoted to the next unit
  (`formatBytes(1048575)` → `"1 MB"`).

## Example

```ts
formatBytes(0);             // → "0 Bytes"
formatBytes(1024);          // → "1 KB"
formatBytes(1_572_864);     // → "1.5 MB"
formatBytes(1_073_741_824); // → "1 GB"
```
