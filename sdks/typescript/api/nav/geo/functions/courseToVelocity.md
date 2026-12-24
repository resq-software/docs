# Function: courseToVelocity()

> **courseToVelocity**(`courseDeg`, `speedKn`): [`LocalOffset`](../interfaces/LocalOffset)

Defined in: [geo.ts:158](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/geo.ts#L158)

Velocity vector for a course and speed, as east/north components in knots.
Course is degrees clockwise from north, so north is `+north` and east is
`+east` — the transpose of the usual maths convention.

## Parameters

### courseDeg

`number`

### speedKn

`number`

## Returns

[`LocalOffset`](../interfaces/LocalOffset)
