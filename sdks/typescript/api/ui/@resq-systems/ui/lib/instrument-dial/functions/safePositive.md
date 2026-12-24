# Function: safePositive()

> **safePositive**(`value`, `fallback`): `number`

Defined in: [packages/ui/src/lib/instrument-dial.ts:66](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/instrument-dial.ts#L66)

A strictly positive, finite value, or `fallback` when the input is neither.
Full-scale ranges and thresholds use this: a zero or negative scale would
divide by zero or invert the display, so it is treated as absent.

## Parameters

### value

`number` \| `undefined`

### fallback

`number`

## Returns

`number`
