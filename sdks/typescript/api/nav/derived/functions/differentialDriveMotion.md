# Function: differentialDriveMotion()

> **differentialDriveMotion**(`leftRadPerSec`, `rightRadPerSec`, `wheelRadiusM`, `trackWidthM`): [`DifferentialDriveMotion`](../interfaces/DifferentialDriveMotion) \| `undefined`

Defined in: [derived.ts:311](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/derived.ts#L311)

Forward kinematics of a differential-drive chassis.

The forward direction only. The inverse — wheel speeds for a desired motion — is a
command and is deliberately absent.

Note that on a four- or six-wheel skid-steer chassis the yaw rate this returns is an
idealisation: fixed wheels cannot all roll about a common centre without scrubbing, so
the real turn rate depends on surface, payload and speed. Compare it against a gyro
rather than trusting it.

## Parameters

### leftRadPerSec

`number` \| `undefined`

Left wheel angular velocity, radians per second.

### rightRadPerSec

`number` \| `undefined`

Right wheel angular velocity, radians per second.

### wheelRadiusM

`number` \| `undefined`

Wheel radius, metres. Must be positive.

### trackWidthM

`number` \| `undefined`

Distance between left and right contact patches, metres. Must be positive.

## Returns

[`DifferentialDriveMotion`](../interfaces/DifferentialDriveMotion) \| `undefined`

Body speed and yaw rate, or `undefined` if any input is missing, non-finite,
  or a geometry term is not positive.
