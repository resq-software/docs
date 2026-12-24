# Interface: Current

Defined in: [derived.ts:40](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/derived.ts#L40)

A current or set-and-drift solution.

## Properties

### drift

> **drift**: `number`

Defined in: [derived.ts:57](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/derived.ts#L57)

Current magnitude, in whatever speed unit the inputs used.

Deliberately not named for a unit — the solver is unit-neutral, so labelling it
`driftKn` would call a metres-per-second input knots.

***

### setDeg?

> `optional` **setDeg?**: `number`

Defined in: [derived.ts:50](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/derived.ts#L50)

The direction the current flows **toward**, degrees true in `[0, 360)`.

Note the asymmetry with wind, which is named for the direction it comes **from**.
Getting this backwards is the classic error, so it is stated on the type.

Absent when [Current.drift](#drift) is zero: a zero vector has no direction, and
reporting `0` there would claim the current sets due north.
