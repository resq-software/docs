# Function: findInvalidJitter()

> **findInvalidJitter**(`value`): `string` \| `undefined`

Defined in: [packages/http/src/options.ts:736](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L736)

Checks the `retryJitter` option.

## Parameters

### value

`unknown`

The option as passed; `undefined` means "use the default".

## Returns

`string` \| `undefined`

A message naming the option, what it accepts and what it got (a
  string quoted, and cut past MAX\_SHOWN\_STRING characters), or
  `undefined` when the value is absent or accepted.
