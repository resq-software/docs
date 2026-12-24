# Function: optional()

> **optional**(`value`): `number` \| `undefined`

Defined in: [numeric.ts:38](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/numeric.ts#L38)

A finite number, or `undefined` when the input is absent or non-finite.

Absent readings must stay absent rather than collapsing to 0: the instruments
these adapters feed draw a blank readout for `undefined` and a real value for
`0`, so conflating the two would invent telemetry.

## Parameters

### value

`number` \| `undefined`

## Returns

`number` \| `undefined`
