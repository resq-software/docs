# Function: resolveResponseType()

> **resolveResponseType**(`options`): \{ `ok`: `true`; `responseType`: [`ResponseType`](../../types/type-aliases/ResponseType); \} \| \{ `message`: `string`; `ok`: `false`; \}

Defined in: packages/http/src/options.ts:682

Checks the `responseType` option and reads it once, inside a guard, as
[resolveBodyType](./resolveBodyType) reads `bodyType`.

## Parameters

### options

The call's options; a missing `responseType` means `"json"`.

#### responseType?

`unknown`

## Returns

\{ `ok`: `true`; `responseType`: [`ResponseType`](../../types/type-aliases/ResponseType); \} \| \{ `message`: `string`; `ok`: `false`; \}

The response type, or a message naming the option, what it accepts
  and what it got.
