# Function: isPromise()

> **isPromise**(`value`): `value is Promise<unknown>`

Defined in: [\_utils.ts:34](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/_utils.ts#L34)

Narrow `value` to a thenable (native `Promise` or a duck-typed then-able).

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is Promise<unknown>`

`true` when `value` exposes a callable `then`.
