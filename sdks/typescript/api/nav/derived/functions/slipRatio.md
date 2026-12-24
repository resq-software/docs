# Function: slipRatio()

> **slipRatio**(`groundSpeedMs`, `wheelSpeedMs`): `number` \| `undefined`

Defined in: [derived.ts:152](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/derived.ts#L152)

Driven-wheel slip ratio, `1 - groundSpeed / wheelSpeed`.

`0` is pure rolling, `1` is a wheel spinning with no translation. Some slip is required
to generate soil shear at all; sustained high slip means the vehicle is excavating
rather than driving.

## Parameters

### groundSpeedMs

`number` \| `undefined`

Speed over ground from GNSS or SLAM, metres per second.

### wheelSpeedMs

`number` \| `undefined`

Wheel rim speed from encoders, metres per second.

## Returns

`number` \| `undefined`

Slip ratio, or `undefined` if either input is missing, non-finite, or the
  wheel is not turning — a stationary wheel has no defined slip, and returning `0`
  there would read as perfect traction.
