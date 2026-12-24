# Function: isReading()

> **isReading**(`value`): `value is number`

Defined in: [packages/ui/src/lib/instrument-dial.ts:38](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/instrument-dial.ts#L38)

Whether a prop carries a usable reading. Narrows `number | undefined` to
`number`, so an instrument can tell "absent" apart from zero and leave a
readout blank rather than displaying a fabricated 0.

## Parameters

### value

`number` \| `undefined`

## Returns

`value is number`
