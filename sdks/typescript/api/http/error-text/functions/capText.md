# Function: capText()

> **capText**(`text`, `max`): `string`

Defined in: packages/http/src/error-text.ts:48

Returns `text` cut to at most `max` UTF-16 code units, with `...` appended
when anything was cut. The cut never splits a surrogate pair (it backs off one
unit instead), so valid text stays well-formed. `Infinity` keeps the whole text.

## Parameters

### text

`string`

### max

`number`

## Returns

`string`
