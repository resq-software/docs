# Function: valueToAngle()

> **valueToAngle**(`value`, `min`, `max`, `startAngle`, `sweep`): `number`

Defined in: [packages/ui/src/lib/instrument-dial.ts:97](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/instrument-dial.ts#L97)

Map a scale `value` (clamped to `[min, max]`) to an angle, starting at
`startAngle` and covering `sweep` degrees. A zero-width range maps to
`startAngle`.

## Parameters

### value

`number`

### min

`number`

### max

`number`

### startAngle

`number`

### sweep

`number`

## Returns

`number`
