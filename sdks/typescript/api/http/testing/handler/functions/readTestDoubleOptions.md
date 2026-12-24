# Function: readTestDoubleOptions()

> **readTestDoubleOptions**(`owner`, `options`): [`CheckedOptions`](../interfaces/CheckedOptions)

Defined in: packages/http/src/testing/handler.ts:274

Checks a test double's options.

## Parameters

### owner

`string`

### options

`unknown`

## Returns

[`CheckedOptions`](../interfaces/CheckedOptions)

## Throws

A `TypeError` for anything but an options object with known
  fields, and a `RangeError` for an invalid `maxRequestBodyBytes`.
