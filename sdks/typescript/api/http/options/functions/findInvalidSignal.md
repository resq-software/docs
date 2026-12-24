# Function: findInvalidSignal()

> **findInvalidSignal**(`signal`): `string` \| `undefined`

Defined in: packages/http/src/options.ts:775

Checks the `signal` option.

## Parameters

### signal

`unknown`

The option as passed; `undefined` means "no signal".

## Returns

`string` \| `undefined`

A message naming the option and what it got, or `undefined` when the
  value is absent or usable.
