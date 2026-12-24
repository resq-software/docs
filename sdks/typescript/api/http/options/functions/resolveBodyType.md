# Function: resolveBodyType()

> **resolveBodyType**(`options`): \{ `bodyType`: [`BodyType`](../type-aliases/BodyType); `ok`: `true`; \} \| \{ `message`: `string`; `ok`: `false`; \}

Defined in: [packages/http/src/options.ts:709](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L709)

Checks the `bodyType` option and reads it once, inside a guard: a getter that
throws is an invalid option rather than a defect, and one that answers
differently later cannot change how the body is sent.

## Parameters

### options

The call's options; a missing `bodyType` means `"json"`.

#### bodyType?

`unknown`

## Returns

\{ `bodyType`: [`BodyType`](../type-aliases/BodyType); `ok`: `true`; \} \| \{ `message`: `string`; `ok`: `false`; \}

The body type, or a message naming the option, what it accepts and
  what it got.
