# Function: defaultMemoKey()

> **defaultMemoKey**(`args`): `string`

Defined in: [\_utils.ts:109](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/_utils.ts#L109)

Build the default memoization key for an argument list: a type-aware
`JSON.stringify` that keeps `null`, `undefined`, `NaN`, `Infinity`,
`-Infinity`, bigints and functions distinct (plain `JSON.stringify` maps the
first five of these to `null` or throws). Functions are keyed by identity;
symbols by their description, so distinct symbols sharing a description still
collide — supply a `keyResolver` for those.

## Parameters

### args

readonly `unknown`[]

The call arguments.

## Returns

`string`

A string key.

## Throws

When the arguments contain a circular reference.
