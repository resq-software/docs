# Function: withStaleness()

> **withStaleness**(`label`, `stale`): `string`

Defined in: [packages/ui/src/lib/instrument-dial.ts:57](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/instrument-dial.ts#L57)

Mark an instrument's accessible label as stale.

Staleness leads rather than trails: an operator hearing "Stale" first knows
to distrust the numbers that follow, where a suffix arrives too late. It is
applied even to a caller-supplied `label`, because a custom name does not
make a frozen reading fresh.

Instruments take `stale` as a boolean rather than a timestamp on purpose.
They are pure and hold no timer, so a component given `timestamp` + `maxAge`
could not notice itself going stale — it would only re-evaluate when some
*other* prop changed, which is exactly when the reading is still moving. The
app already has the render loop, so it owns the clock; see `isStale` in
`@resq-systems/ui/adapters`.

## Parameters

### label

`string`

### stale

`boolean` \| `undefined`

## Returns

`string`
