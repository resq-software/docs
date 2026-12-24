# Function: findInvalidOriginLimit()

> **findInvalidOriginLimit**(`value`): `string` \| `undefined`

Defined in: [packages/http/src/origin-limit.ts:176](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/origin-limit.ts#L176)

**`Internal`**

Checks the `originLimit` option.

## Parameters

### value

`unknown`

The option as passed; `undefined` means "no limit".

## Returns

`string` \| `undefined`

A message naming the option and what it got, or `undefined` when the
  value is absent or a limit.
